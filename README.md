## Hei, jeg er Kim 👋

Karriereskifter: over ti år med å drive egne serveringssteder, i dag kjøkkensjef, og nå utvikler. Jeg bygger med AI som utviklingspartner, og har lært at det bare fungerer når det står skikkelig kvalitetskontroll rundt: automatiske sjekker, tester og systemer som tåler å stå i daglig drift.

Her er noen av tingene jeg har bygget. De tre første kan du åpne og kjøre selv.

### Kan leses og kjøres

**[mcp-booking-bridge](https://github.com/Northorium/mcp-booking-bridge)** *(offentlig)* lar en restaurant styre bordbestillingene sine ved å snakke med en assistent på telefonen, i stedet for å klikke seg gjennom et bookingprogram. Du spør «har vi plass til seks på fredag?» eller sier «legg inn Per klokka sju». Det interessante ligger i sikkerheten: assistenten kan se og legge inn bestillinger, men aldri slette, den gjør aldri en endring uten et tydelig ja først, og den nekter å handle på skjulte instruksjoner den måtte komme over i tekst. En liten MCP-server i Next.js, med en mock så den kjører rett ut av boksen.

**[voice-redline](https://github.com/Northorium/voice-redline)** *(offentlig)* hjelper deg å skrive kundemeldinger som høres ut som et menneske, ikke en bedrift eller en AI. Du imiterer ekte setninger i stedet for å følge regler, og en liten mekanisk sjekker fanger robot-tegnene (tankestrek, korporat-fraser, for mange emoji) før teksten går ut. Den kommer med en oppdiktet demo-stemme så den kjører rett ut av boksen, og en lærings-loop som skrubber persondata før noe læres.

**[jobbsok-platform](https://github.com/Northorium/jobbsok-platform)** *(offentlig)* er en personlig jobbsøk-plattform. Automatisk feed fra NAV/Arbeidsplassen filtrert på yrkestaksonomi, Kanban for søknadsløpet, og en Claude-drevet søknadsgenerator med harde anti-mal-regler. Next.js 16, TypeScript, og en klikkbar demo på forsiden.

### I daglig drift (privat kode)

**Bookingsystem for Essa på Ljan** er bygget for restauranten der jeg er kjøkkensjef, og er i daglig produksjonsbruk. Selskaps- og cateringhenvendelser falt tidligere mellom Gmail, kalender og regneark. Nå har hver booking en tydelig status fra første forespørsel til gjennomført besøk, systemet sjekker ledighet mot Google Calendar, og foreslår kundesvar i restaurantens egen tone.

**Deploy-pipeline for gamblino.com** behandler et live WordPress-nettsted som ekte programvare: versjonert kode, utrulling av bare det som faktisk er endret, og automatiske skjermbilder på tre skjermstørrelser etter hver deploy for å fange feil før de treffer besøkende.

**Eget rammeverk for AI-drevet utvikling** er en skill-pack for Claude Code med en fast arbeidsflyt fra idé til ferdig kode, der kvalitetsgaten er en maskinell sjekk og ikke en modell som sier «ser bra ut». Den nekter å slippe gjennom en commit uten en godkjent sjekk for akkurat den versjonen.

### Slik jobber jeg

Jeg kommer fra en bransje der ting må fungere i praksis hver eneste dag. Det preger måten jeg bygger på: små systemer som løser et konkret problem, satt i produksjon tidlig, med automatiske sjekker som gjør at jeg tør å endre dem. AI gjør meg rask, verifiseringen gjør at det holder.

📫 kim.andre.kristensen@gmail.com
