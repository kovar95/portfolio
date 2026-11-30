---
title: 'Napravio sam AI bota za code review na Bitbucket-u — evo kako'
description: 'Anthropic-ov Code Review radi samo na GitHub-u. Evo kako da uz Bitbucket Pipelines i Claude API napravite bota koji ostavlja komentare na pull request, koliko to košta i gde su zamke.'
date: 2026-12-01
tags: ['AI', 'code review', 'Bitbucket', 'Claude']
---

Kratak odgovor: AI bot za code review na Bitbucket-u je jedan korak u **Bitbucket Pipelines** koji se pokreće na svaki pull request, uzme diff preko Bitbucket API-ja, pošalje ga Claude-u i vrati nalaze kao **inline komentare** na PR. Ceo skript ima pedesetak linija, a jedan review srednjeg PR-a sa Sonnet modelom košta nekoliko centi.

Zašto uopšte praviti svog bota? Zato što Anthropic-ov upravljani Code Review i dalje radi samo sa GitHub-om, a za GitLab postoji zvanično CI uputstvo — Bitbucket je ostao bez toga. Na [GitHub-u Claude Code-a](https://github.com/anthropics/claude-code/issues/40829) postoji i otvoren zahtev za Bitbucket Pipelines integraciju. A mnogo firmi u Srbiji, posebno one koje rade za klijente iz EU, i dalje drže kod na Bitbucket-u jer su već u Jira ekosistemu.

## Koje opcije postoje za AI code review na Bitbucket-u?

Pre nego što pišete kod, vredi znati da imate tri puta:

| Opcija | Kako radi | Prednost | Mana |
| --- | --- | --- | --- |
| **Atlassian Code Reviewer** (bivši Rovo Dev code review) | ugrađen u Bitbucket Cloud | nula podešavanja | troši Rovo kredite, manje kontrole nad pravilima |
| **Claude Code u Pipelines-u** (`claude -p`) | ceo agent radi u CI koraku | vidi ceo repozitorijum, ne samo diff | sporiji i skuplji po PR-u |
| **Sopstveni skript + Claude API** | diff → model → komentari | potpuna kontrola, najjeftinije | sami održavate kod |

Atlassian-ov [Code Reviewer](https://support.atlassian.com/rovo/docs/how-code-reviewer-uses-rovo-credits/) je od novembra dostupan uz plaćenu Jira pretplatu, a naplata Rovo kredita kreće **3. decembra 2026.** Krediti idu iz zajedničkog fonda organizacije, a potrošnja zavisi od veličine PR-a i toga koliko često se review pokreće. Ako vam to odgovara — super, ne morate ništa da pravite.

Ja sam išao trećim putem, jer želim da tačno znam koja pravila model dobija i koliko svaki review košta.

## Kako izgleda arhitektura bota?

Četiri koraka, bez servera i bez webhook-a:

1. **Okidač** — Bitbucket Pipelines ima posebnu sekciju `pull-requests`, koja se pokreće kad se PR otvori i na svaki novi push u njegovu granu.
2. **Diff** — skript povlači diff preko [Bitbucket Cloud REST API-ja](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pullrequests/) (`/pullrequests/{id}/diff`).
3. **Model** — diff ide Claude-u, uz sistemski prompt sa pravilima tima. Model vraća JSON listu nalaza.
4. **Komentari** — svaki nalaz postaje inline komentar na tačnoj liniji, preko `/pullrequests/{id}/comments` sa poljem `inline`.

Pipelines već daje promenljive `BITBUCKET_WORKSPACE`, `BITBUCKET_REPO_SLUG` i `BITBUCKET_PR_ID`, tako da skript zna o kom PR-u je reč.

## Kako da podesite Bitbucket Pipelines?

U `bitbucket-pipelines.yml` dodajte:

```yaml
pipelines:
  pull-requests:
    '**':
      - step:
          name: AI review
          image: node:22
          script:
            - npm install @anthropic-ai/sdk
            - node scripts/ai-review.mjs
```

Zatim u *Repository settings → Repository variables* dodajte dve **secured** promenljive: `ANTHROPIC_API_KEY` i `BB_TOKEN`.

Važna izmena iz ove godine: Bitbucket Cloud je [prestao da prihvata app passwords](https://www.atlassian.com/blog/bitbucket/bitbucket-cloud-enters-phase-2-of-app-password-deprecation) — nove nisu mogle da se prave od septembra 2025, a od **9. juna 2026.** ostali su samo tokeni. Ako na internetu nađete stari tutorijal sa app password-om, neće raditi. Za bota je najzgodniji **repository access token** sa dozvolama za čitanje repozitorijuma i pisanje na pull request — komentari se onda ne pojavljuju pod vašim imenom, već pod imenom tokena.

## Kako izgleda skript?

Ovo je skraćena verzija, dovoljna da razumete princip:

```js
// scripts/ai-review.mjs
import Anthropic from '@anthropic-ai/sdk';

const { BITBUCKET_WORKSPACE: ws, BITBUCKET_REPO_SLUG: repo, BITBUCKET_PR_ID: pr, BB_TOKEN } = process.env;
const api = `https://api.bitbucket.org/2.0/repositories/${ws}/${repo}/pullrequests/${pr}`;
const headers = { Authorization: `Bearer ${BB_TOKEN}`, 'Content-Type': 'application/json' };

const diff = await (await fetch(`${api}/diff`, { headers })).text();
if (diff.length > 200_000) process.exit(0); // prevelik PR — preskoči

const claude = new Anthropic(); // čita ANTHROPIC_API_KEY
const res = await claude.messages.create({
  model: 'claude-sonnet-5-5',
  max_tokens: 4000,
  system: `Ti si iskusan frontend reviewer (React, TypeScript).
Prijavi samo stvarne bagove, bezbednosne probleme i greške u logici. Bez komentara o stilu.
Vrati isključivo JSON niz: [{"path": "src/...", "line": 12, "comment": "..."}]. Ako nema problema, vrati [].`,
  messages: [{ role: 'user', content: diff }],
});

const findings = JSON.parse(res.content[0].text);
for (const f of findings.slice(0, 10)) {
  await fetch(`${api}/comments`, {
    method: 'POST',
    headers,
    body: JSON.stringify({
      content: { raw: `**AI review:** ${f.comment}` },
      inline: { path: f.path, to: f.line },
    }),
  });
}
```

Tri stvari koje sam namerno ugradio:

- **Limit od 10 komentara.** Bot koji ostavi 40 komentara niko ne čita.
- **Pravilo „bez stila”.** Za formatiranje postoje Prettier i ESLint. Model treba da traži ono što linter ne vidi.
- **Preskakanje ogromnih PR-ova.** Generisani fajlovi i `package-lock.json` samo troše tokene — još bolje je da ih izbacite iz diff-a pre slanja.

U produkciji bih `JSON.parse` zamenio strukturisanim izlazom (tool use), jer model ponekad umota JSON u Markdown blok, a parsiranje tada pukne.

## Koliko košta AI code review po pull requestu?

Po [zvaničnom cenovniku](https://platform.claude.com/docs/en/about-claude/pricing), Claude Sonnet 5.5 košta **2 $ po milion ulaznih i 10 $ po milion izlaznih tokena**, a Haiku 5.5 **0,10 $ / 0,50 $** (za promptove do 100.000 tokena). Za tipičan PR od oko 20.000 tokena diff-a i 2.000 tokena odgovora:

| Model | Cena po review-u (okvirno) | 500 PR-ova mesečno |
| --- | --- | --- |
| Haiku 5.5 | ~0,003 $ | ~1,5 $ |
| Sonnet 5.5 | ~0,06 $ | ~30 $ |
| Opus 5.5 | ~0,12 $ | ~60 $ |

To su brojke reda veličine, ne garancija — veliki PR-ovi i dugi sistemski promptovi ih podižu. Dobra kombinacija je Haiku za brzu proveru na svaki push i Sonnet tek kad PR pređe u „ready for review”. Pošto se sistemski prompt ponavlja na svakom pozivu, prompt caching ga dodatno pojeftinjuje.

## Šta AI review hvata, a šta ne?

U mom radu sa React i TypeScript projektima, AI review je najkorisniji za stvari koje čovek lako previdi kad je umoran: zaboravljen `await`, `useEffect` bez zavisnosti, nehvatanu grešku iz API poziva, ključ koji je slučajno završio u kodu. Slabiji je u proceni arhitekture i poslovne logike — ne zna zašto je tim nešto uradio baš tako.

Zato ga tretiram kao prvog, brzog reviewer-a, ne kao zamenu za kolegu. Isto pravilo koje sam opisao u tekstu o [tome kako koristim Claude Code](/sr/blog/kako-koristim-claude-code/): AI predlaže, čovek odlučuje.

## Na šta da pazite pre nego što uključite bota?

- **Duplirani komentari.** Pipelines se pokreće na svaki push u PR, pa bot može da ponovi isti nalaz. Rešenje: pre objave pročitajte postojeće komentare i preskočite one koje je bot već ostavio.
- **Podaci klijenta.** Diff odlazi na Anthropic API. Proverite da li ugovor sa klijentom to dozvoljava.
- **Pravila tima u fajlu.** Sistemski prompt držite u repozitorijumu (npr. `REVIEW.md`), da svi vide i menjaju pravila kroz PR.
- **Gotovi alati.** Ako vam ne treba kontrola, Claude Code ima zvanične [plugine za code review](/sr/blog/claude-code-mods-i-plugini/) koje možete pokrenuti i lokalno, pre push-a.

## Česta pitanja

**Da li Claude Code zvanično podržava Bitbucket?**
Ne kao GitHub. Upravljani Code Review radi samo na GitHub-u, a CI uputstva postoje za GitHub Actions i GitLab. Na Bitbucket-u Claude Code možete pokrenuti u Pipelines koraku sa `claude -p` ili pozivati API direktno, kao u ovom tekstu.

**Da li radi sa Bitbucket Data Center-om?**
Princip je isti, ali je REST API drugačiji (drugi URL-ovi i format inline komentara), a umesto Pipelines-a obično se koristi Jenkins ili Bamboo.

**Koji model da izaberem?**
Za početak Sonnet 5.5 — dobar odnos kvaliteta i cene. Haiku 5.5 je odličan za brze, jeftine provere, a Opus ima smisla samo za kritične delove koda.

**Da li bot može sam da odobri ili blokira PR?**
Može preko API-ja, ali ne preporučujem. Neka ostavlja komentare, a merge neka ostane ljudska odluka.

---

Kod i ostali eksperimenti su na mom [GitHub-u](https://github.com/kovar95), a o AI alatima u svakodnevnom radu pišem i na [LinkedIn-u](https://www.linkedin.com/in/kovar95/). Ako vašem timu treba pomoć oko ovakvog podešavanja — ili vam treba brz, moderan sajt — javite se preko stranice [izrada sajta](/sr/izrada-sajta/).
