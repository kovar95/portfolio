---
title: 'Claude Code u 2026: šta se promenilo za godinu dana'
description: 'Novi modeli, auto mode, subagenti, cloud sesije, code review i mods: pregled Claude Code-a u 2026. i šta od toga stvarno vredi koristiti u frontend radu.'
date: 2026-12-14
tags: ['Claude Code', 'AI', 'frontend', 'pregled godine']
---

Kratak odgovor: Claude Code je u 2026. prestao da bude „asistent u terminalu” i postao alat koji vodi više agenata odjednom. Najveće promene su **auto mode** umesto stalnog odobravanja komandi, **subagenti koji rade u pozadini**, **cloud sesije** koje rade i kad zatvorite laptop, ugrađen **code review** i **plugini i mods**. Za frontend developera najviše vrede tri stvari: auto mode, provera u browser-u i review pre merge-a.

Tempo je bio neverovatan. Po [pregledu godine na cc.bruniaux.com](https://cc.bruniaux.com/guide/claude-2026-year-in-review), od januara do 9. decembra izašlo je **297 stabilnih verzija** (od 2.0.77 do 2.1.341), a paket `@anthropic-ai/claude-code` je u 30 dana do 8. decembra preuzet oko **69 miliona puta** sa npm-a. Niko normalan ne prati sve to, pa evo šta je zaista bitno.

## Šta se najviše promenilo u Claude Code-u 2026?

| Oblast | Početak 2026. | Kraj 2026. |
| --- | --- | --- |
| Dozvole | odobravate skoro svaku komandu | auto mode: klasifikator pušta bezbedne akcije, blokira rizične |
| Paralelni rad | jedna sesija, jedan zadatak | subagenti u pozadini, worktree-ovi, `claude agents` pregled |
| Gde radi | uglavnom terminal na vašem računaru | terminal, desktop, VS Code, web i cloud sesije |
| Review | ručno, ili preko spoljnih alata | `/code-review`, `/ultrareview`, Code Review za timove |
| Proširenja | skill-ovi i MCP serveri | zvanični marketplace plugin-a i mods |
| Modeli | Opus 4.x / Sonnet 4.x | Sonnet 5, Opus 5.5 i Fable 5.2, sa kontekstom od 1M tokena |

Ispod je svaka oblast ukratko, sa datumima iz [zvaničnog „What's new” pregleda](https://code.claude.com/docs/en/whats-new).

## Koji modeli pokreću Claude Code krajem 2026?

Promenilo se nekoliko generacija. **Sonnet 5** je postao podrazumevani model 30. juna, **Opus 5** u julu, a **Opus 5.5** 22. septembra. Na vrhu je **Fable 5.2** (od 9. novembra). Svi noviji modeli imaju kontekst od milion tokena, što za frontend znači da agent može da drži u glavi ceo manji projekat — komponente, stilove i konfiguraciju — bez stalnog sažimanja.

Praktičan savet: ne morate uvek najjači model. Za rutinske izmene (tekstovi, stilovi, mala komponenta) Sonnet je brži i troši manje limita. Opus ostavite za refaktorisanje i greške koje ne umete da objasnite.

## Šta je auto mode i da li ga treba uključiti?

Auto mode je stigao kao research preview u martu, na Pro plan u maju, a od **14. avgusta je podrazumevan** za nove sesije na Pro, Max i Team planovima. Umesto da vas Claude pita za svaku komandu, klasifikator u pozadini procenjuje šta je bezbedno. Tokom godine je dobio i konkretna pravila: blokira destruktivne git komande kada niste tražili brisanje izmena i pita pre `rm -rf` sa nepoznatim putanjama.

Za većinu frontend projekata auto mode je razumna sredina između „odobri sve ručno” i opasnog `--dangerously-skip-permissions`. Ako radite na projektu sa osetljivim podacima, od oktobra postoji podešavanje `permissions.blockWritesOutsideWorkingDirectories`, koje sprečava izmene fajlova van foldera projekta (ali ne pokriva shell komande — to piše i u dokumentaciji).

## Kako rade subagenti, worktree i agent view?

Ovo je najveća promena u načinu rada. U februaru je stigao `--worktree`, koji svaku sesiju pokreće u zasebnoj git kopiji, pa dva agenta ne gaze isti fajl. U maju su došli `claude agents` (jedan ekran za sve sesije: šta radi, šta čeka vas, šta je gotovo) i `/goal`, koji drži Claude na zadatku dok uslov ne bude ispunjen. Od jula subagenti podrazumevano rade u pozadini, a od avgusta mogu da nasleđuju ceo razgovor.

Šta to znači u praksi: dok glavni agent pravi novu stranicu, subagent može da proveri pristupačnost postojećih komponenti, a drugi da ažurira zavisnosti — svaki u svom worktree-u. U mom radu sa React/Astro projektima pravilo ostaje isto kao u [tekstu o workflow-u](/sr/blog/kako-koristim-claude-code/): jasan zadatak i provera koju agent može sam da pokrene. Paralelizam bez provere samo brže pravi greške.

Kod mene je to svakodnevica, jer radim na više projekata istovremeno. Ovaj sajt je dobar primer: od 21 commit-a u njegovoj git istoriji, 15 nosi potpis `Co-Authored-By: Claude`. A provera je ugrađena u sam projekat — build pada ako nekom postu fali srpska ili engleska verzija, pa agent ne može da „završi” posao na pola.

## Može li Claude Code da radi dok vi spavate?

Može. **Cloud sesije** su opšte dostupne na Pro, Max i Team planovima od 23. septembra. **Routines** (od aprila) pokreću agenta po rasporedu, na GitHub događaj ili preko API-ja, a od novembra zakazani zadaci i `/loop` mogu da traju do 30 dana. Uz to su stigla push obaveštenja na telefon kad zadatak završi ili mu trebate.

Ovo je korisno za dosadne, ponovljive poslove: noćna provera linkova i build-a ili nedeljni izveštaj o zavisnostima.

Kod mene su to blogovi. I ovaj tekst je počeo kao zakazani zadatak: jednom nedeljno agent pročita plan tema, proveri sveže činjenice na webu, napiše srpsku i englesku verziju i upiše ih u repo. Ja ih pročitam, dopunim i objavim sam — agent ne commit-uje i ne push-uje. Isti princip koristim za sajt nutricionistkinje [nutrifitnatasa.com](https://nutrifitnatasa.com), gde nedeljni SEO tekst prvo stigne meni na mejl, pa tek onda ide na sajt.

## Šta je novo za code review?

Review je postao poseban deo proizvoda. `/ultrareview` (april) šalje flotu agenata da traže bagove u cloud-u, `/code-review` (maj) prijavljuje greške u ispravnosti lokalno, a **Code Review je opšte dostupan za Team i Enterprise od 15. oktobra**. U verziji 2.1.334 (1. decembar) `/code-review` čita i [`REVIEW.md` fajlove po folderima](https://claudekit.io/en/updates/claude-code-2-1-334/), pa možete imati posebna pravila za `components/` i posebna za API.

Taj obrazac znam iz prakse. Na poslu koristim agenta za review pull request-ova koji pravila i kontekst projekta drži u Markdown fajlovima, a kad primeti da se ista primedba ponavlja, predloži mi da dopunim pravila. Sada je to ugrađeno u sam Claude Code.

Ako vaš tim koristi Bitbucket, a ne GitHub, pogledajte kako sam [napravio AI bota za code review na Bitbucket-u](/sr/blog/ai-code-review-bot-bitbucket/).

## Šta su doneli plugini i mods?

Zvanični marketplace plugin-a i **mods** (od verzije 2.1.287, 1. oktobra) omogućili su da menjate sam Claude Code: paneli, nove komande, presretanje rizičnih poziva. Detaljno sam o tome pisao u tekstu [Claude Code mods i zvanični plugini](/sr/blog/claude-code-mods-i-plugini/). Jedna sitnica koja štedi vreme: od septembra Claude Code čita `AGENTS.md` kad projekat nema `CLAUDE.md`, pa ista uputstva rade i za druge AI alate.

## Šta je novo u decembru?

Decembar je za sada miran, uglavnom popravke ([pregled izdanja](https://www.havoptic.com/releases/claude-code/2026/12/index.md)). Vredi znati za:

- `/plugin install` sada prima git adresu, pa plugin možete instalirati direktno iz repoa;
- `REVIEW.md` po folderima u `/code-review`;
- komande u sandbox-u više ne čitaju sačuvane SSH i cloud prijave (2.1.341, 9. decembar) — dobra bezbednosna promena ako pustite agenta da radi sam.

## Šta od svega ovoga stvarno koristiti kao frontend developer?

Kratka lista, umesto „uključi sve”:

1. **Auto mode** — manje prekida, uz razumnu zaštitu.
2. **Proveru u browser-u** — preko Playwright plugin-a ili ugrađenog browser-a u desktop aplikaciji. Frontend koji agent nije video nije proveren. Na jednom poslovnom projektu repo nema Playwright, pa agent stranicu proverava u browser-u preko svog konektora.
3. **`/code-review` pre svakog PR-a** — hvata sitnice pre nego što ih vidi kolega.
4. **Jedan worktree po većem zadatku** — bez mešanja izmena.
5. **Cloud sesiju ili rutinu** za jedan dosadan, ponovljiv posao.

Ostalo (dynamic workflows sa stotinama subagenata, Code Mode, self-hosted okruženja) je korisno za velike timove i eksperimente, ne za sajt male firme.

## Česta pitanja

**Koliko košta Claude Code krajem 2026?**
Nije dostupan na besplatnom planu. Po [zvaničnom cenovniku](https://claude.com/pricing) Pro košta 20 $ mesečno (17 $ uz godišnju pretplatu), a Max od 100 $ mesečno.

**Da li je auto mode bezbedan?**
Bezbedniji je od preskakanja dozvola, ali nije zamena za review. Za osetljive projekte dodajte pravila zabrane i ograničite pisanje na folder projekta.

**Da li mi treba Max plan za subagente i cloud sesije?**
Ne nužno. Cloud sesije rade na Pro planu, ali paralelni agenti brže troše limit, pa Max ima smisla ako redovno pokrećete više sesija odjednom.

**Kako da pratim nove verzije bez gubljenja vremena?**
Nedeljni [„What's new” pregled](https://code.claude.com/docs/en/whats-new) je dovoljan. Kompletan changelog čitajte samo kad vas nešto konkretno zanima.

---

Svake nedelje pišem šta mi u radu sa AI alatima stvarno pomaže, a šta je samo buka. Pratite me na [LinkedIn-u](https://www.linkedin.com/in/kovar95/), a kod je na [GitHub-u](https://github.com/kovar95). Ako vam treba brz, moderan sajt za firmu, pogledajte [izradu sajta](/sr/izrada-sajta/).
