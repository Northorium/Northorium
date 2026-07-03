## Hei, jeg er Kim 👋

Karriereskifter: over ti år med drift og ledelse i restaurantbransjen, nå
utvikler. Jeg bygger alt med AI som utviklingspartner (Claude Code), og har
lært at det bare fungerer med skikkelig kvalitetskontroll rundt: automatisert
verifisering, deterministiske sjekker og systemer som tåler daglig drift.

### Ting jeg har bygget

**[jobbsok-platform](https://github.com/Northorium/jobbsok-platform)** —
personlig jobbsøk-plattform. Automatisk feed fra NAV/Arbeidsplassen filtrert
på yrkestaksonomi, Kanban for søknadsløpet, og en Claude-drevet
søknadsgenerator med harde anti-mal-regler. Next.js 16, React 19, TypeScript,
Upstash Redis. *(Offentlig — koden kan leses, og appen har en klikkbar demo.)*

**Bookingsystem for Essa på Ljan** *(privat — ekte forretningsdata)* —
bygget for restauranten der jeg er kjøkkensjef, i daglig produksjonsbruk.
Selskaps- og cateringhenvendelser falt mellom Gmail, kalender og regneark;
nå har hver booking en tydelig status fra forespørsel til gjennomført.
Sjekker ledighet mot Google Calendar, holder styr på kontrakter og forskudd,
og foreslår kundesvar med Claude API i restaurantens egen tone. Next.js,
Google Sheets/Calendar som datalag, Apps Script for daglig morgenrapport.

**Deploy-pipeline for gamblino.com** *(privat)* — behandler et live
WordPress-nettsted som ekte programvare: versjonert kode, sjekksumbasert
deploy av bare det som er endret, automatisk invalidering av fire cachelag,
og Playwright-skjermbilder på tre skjermstørrelser etter hver deploy for å
fange visuelle regresjoner. Python, WP-CLI, SSH.

**Eget rammeverk for AI-drevet utvikling** *(privat)* — skill-pack for
Claude Code med en fast loop (krav → PRD → issues → TDD → review), der
kvalitetsgaten er en deterministisk exit-kode, ikke en modell som sier «ser
bra ut». Inkluderer commit-hook som nekter commits uten godkjent sjekk for
akkurat den SHA-en, og en læringsloop i SQLite. Bash, Python (kun stdlib).

### Slik jobber jeg

Jeg kommer fra en bransje der ting må fungere i praksis hver eneste dag.
Det preger måten jeg bygger på: små systemer som løser et konkret problem,
satt i produksjon tidlig, med automatiske sjekker som gjør at jeg tør å
endre dem. AI gjør meg rask; verifiseringen gjør at det holder.

📫 kim.andre.kristensen@gmail.com
