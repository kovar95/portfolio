---
title: 'Studija slučaja: sajt za nutricionistkinju sa SEO blogom na autopilotu'
description: 'Kako je napravljen NutriFit, sajt nutricionistkinje iz Beograda: Astro, jasan put do besplatnog razgovora, e-knjige i blog koji redovno dobija nove tekstove uz AI i ljudsku proveru.'
date: 2026-11-24
tags: ['studija slučaja', 'izrada sajta', 'SEO', 'Astro']
---

Kratak odgovor: sajt za nutricionistkinju koji donosi klijente ima tri stvari — jasnu ponudu sa jednim glavnim pozivom („zakažite besplatan uvodni razgovor”), brz sajt koji se dobro otvara na telefonu i blog koji redovno odgovara na pitanja koja ljudi kucaju u Google. [NutriFit](https://nutrifitnatasa.com) je napravljen upravo po tom receptu: u Astro-u, sa pet e-knjiga i blogom koji od sredine oktobra 2026. dobija novi tekst otprilike svake nedelje.

U nastavku je šta sajt sadrži, zašto je tako postavljen i kako izgleda „blog na autopilotu” kada je tema zdravlje — gde greška nije samo loš SEO, nego i loš savet.

## Šta treba da ima sajt nutricioniste?

Ljudi koji traže nutricionistu obično dolaze sa konkretnim problemom: insulinska rezistencija, Hašimoto, trudnoća, uvođenje hrane bebi. Sajt treba za nekoliko sekundi da im kaže tri stvari: ko ste, gde radite i šta je sledeći korak.

NutriFit je zato kratak i jasan:

| Stranica | Šta radi |
| --- | --- |
| Početna | ko je Nataša Aleksić, diplomirani nutricionista dijetetičar; individualni planovi ishrane — Beograd, Loznica i online |
| O meni | pristup i stručnost |
| Iskustva | priče klijenata, uz napomenu da su rezultati individualni |
| E-knjige | pet vodiča u PDF-u: tri plaćena (2.500–3.500 dinara) i dva besplatna, bez registracije |
| Blog i Recepti | tekstovi o ishrani i recepti koji dovode posete sa Google-a |
| Započnite saradnju | jedan jasan korak: besplatan, neobavezujući uvodni razgovor |

Meta naslov početne strane je „Nutricionista u Beogradu — Nataša Aleksić | NutriFit”. To je bukvalno ono što ljudi kucaju, plus ime — a ime je ono što ChatGPT i Google AI pamte kada nekoga preporučuju. Više o tome sam pisao u tekstu [Kako da vašu firmu preporuče ChatGPT i Google AI](/sr/blog/preporuka-chatgpt-google-ai/).

## Zašto dve vrste poziva na akciju?

Nije svaki posetilac spreman da odmah zakaže razgovor. Zato sajt ima dva puta:

1. **Glavni:** „Zakažite besplatan uvodni razgovor” — za one koji su odlučili da žele plan ishrane.
2. **Sporedni:** „Ili počnite sami — pogledajte e-knjige” — za one koji još istražuju.

Besplatne e-knjige (o endometriozi i o regulaciji hormona) rade kao prvi kontakt: osoba dobije nešto korisno bez rizika i upozna način rada. Plaćeni vodiči — knjiga sa 309 recepata, vodič za trudnice i vodič za uvođenje nemlečne ishrane — donose prihod i od ljudi koji nikada neće zakazati konsultaciju. Za malu praksu u Srbiji to je dobar način da sajt zarađuje i van radnog vremena.

## Zašto Astro, a ne WordPress?

Sajt nutricionistkinje je sadržaj: tekstovi, recepti, slike, nekoliko formi. Nema korisničkih naloga ni složene logike na serveru. Za takve sajtove biram Astro — stranice stižu kao gotov HTML, bez nepotrebnog JavaScript-a, pa se brzo otvaraju na telefonu, a hosting košta malo ili ništa. NutriFit radi na Astro-u 7.1.6. Celo poređenje sa Next.js-om je u tekstu [Next.js ili Astro za sajt male firme](/sr/blog/nextjs-ili-astro/).

Postoji i manje očigledan razlog: blog u Astro-u je folder sa Markdown fajlovima. To je idealan format za automatizaciju, jer novi tekst nije unos u bazu kroz admin panel, već običan fajl koji može da pripremi skripta ili AI agent — i koji može da se pregleda pre objave kao bilo koja izmena koda.

## Kako radi SEO blog na autopilotu?

„Autopilot” ne znači da AI piše i objavljuje šta hoće. Znači da je ponavljajući deo posla automatizovan, a odluke ostaju kod ljudi. Princip izgleda ovako:

1. **Plan tema.** Lista pitanja koja ljudi stvarno kucaju: „insulinska rezistencija jelovnik”, „Hašimoto ishrana”, „mučnina u trudnoći šta jesti”.
2. **Zakazani AI agent** na svakih nekoliko dana uzima sledeću temu, istražuje izvore i piše nacrt u formatu sajta — naslov, opis, podnaslovi, tekst.
3. **Stručna provera.** Nacrt čita nutricionistkinja i ispravlja sve što nije tačno ili nije u skladu sa njenim pristupom.
4. **Objava** je običan build i deploy, kao i svaka druga izmena sajta.

Rezultat se vidi na blogu: prvi tekstovi su izašli 19. oktobra 2026, a do sredine novembra ih je bilo devet — od „Insulinska rezistencija: jelovnik za 7 dana” do „Ašvaganda i štitna žlezda: šta kažu istraživanja”. Svaki tekst se završava sekcijom „Šta ovde nije stalo” koja vodi na odgovarajuću e-knjigu, pa blog ne donosi samo posete nego i prodaju.

Ovaj sistem je rođak onog koji koristim i za sopstveni sajt — opisao sam ga u tekstu [Kako koristim Claude Code kao frontend developer](/sr/blog/kako-koristim-claude-code/).

## Da li Google kažnjava tekstove pisane uz AI?

Ne kažnjava AI kao alat, već tekstove bez vrednosti. U [Google-ovom vodiču za korišćenje generativne AI](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) stoji da AI može da pomogne u istraživanju i strukturi teksta, ali da masovno pravljenje stranica bez dodate vrednosti može da prekrši pravila protiv takozvanog *scaled content abuse*.

Od 1. oktobra 2026. Google u istom vodiču [izričito traži](https://ppc.land/google-tells-sites-to-manually-factcheck-all-ai-content-before-publishing/) da se sav AI sadržaj ručno proveri pre objave — ne samo tekst, nego i naslovi, meta opisi, strukturirani podaci i alt tekst slika. Za temu kao što je zdravlje i ishrana to je dvostruko važno, jer Google takve stranice tretira kao „Your Money or Your Life” sadržaj i od njih očekuje veću stručnost.

Zato su u NutriFit tekstovima važni detalji koji pokazuju stručnost: ime autorke na kraju teksta, napomena da sadržaj ne zamenjuje lekarski pregled i, u tekstu o Hašimotu, lista od petnaestak izvora (NHS, Američko udruženje za štitnu žlezdu, PubMed, EFSA). AI piše brže, ali poverenje gradi struka.

## Šta bih sledeće unapredio?

Studija slučaja nije reklama ako ne kaže i šta još nije gotovo. Na listi za sledeći krug:

- **FAQ sekcije** u tekstovima — kratka pitanja i odgovori koje Google i AI pretraživači lako citiraju.
- **Oznaka tipa „article”** u meta podacima tekstova (sada je svuda „website”) i posebna slika za deljenje na svakom tekstu.
- **Ravnomerniji ritam** — jedan tekst nedeljno umesto povremenih talasa od po tri.
- **Merenje u Google Search Console**: koji tekstovi donose prikaze, a koji vode do e-knjiga i zakazivanja.

## Često postavljana pitanja

**Koliko košta ovakav sajt?**
Prezentacioni sajt sa blogom za malu praksu u Srbiji najčešće košta između nekoliko stotina i nekoliko hiljada evra, zavisno od obima. Detaljan pregled cena je u tekstu [Koliko košta izrada sajta u Srbiji 2026](/sr/blog/koliko-kosta-izrada-sajta/).

**Da li moram sama da pišem tekstove za blog?**
Ne morate da pišete od nule, ali morate da ih pročitate i potpišete. U zdravstvenim temama vaša stručnost je ono što tekst čini vrednim — i za čitaoce i za Google.

**Može li isti sistem da radi za druge delatnosti?**
Može: stomatologe, fizioterapeute, psihologe, veterinare, trenere — svakoga čiji klijenti pre dolaska guglaju pitanja. Menja se plan tema, princip ostaje isti.

**Koliko brzo blog počinje da donosi posete?**
Obično treba nekoliko meseci da Google počne redovno da prikazuje nove tekstove. Zato je redovnost važnija od količine.

---

Imate praksu ili malu firmu i želite sajt koji radi i dok vi radite sa klijentima? [Zatražite ponudu](/sr/izrada-sajta/) — predložiću rešenje sa blogom koji ne zavisi od toga da li ste stigli da pišete ove nedelje.
