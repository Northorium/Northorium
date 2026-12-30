## Hei, jeg er Kim 👋

Juniorutvikler med fagskole i frontend fra GET Academy. Jeg liker å få ting til å flyte: finne ut hvor det stopper opp, fikse det med litt smart kode, og gjøre det sikkert. Mest opptatt av integrasjoner og automatisering der tilgangen er avgrenset, og der et menneske godkjenner det som betyr noe.

Jeg bygger med AI som utviklingspartner, og har lært at det bare fungerer når det står skikkelig kvalitetskontroll rundt: automatiske sjekker, tester og systemer som tåler å stå i daglig drift.

Her er noen av tingene jeg har bygget. De tre første kan du åpne og kjøre selv.

### Kan leses og kjøres

**[mcp-booking-bridge](https://github.com/Northorium/mcp-booking-bridge)** *(offentlig)* lar deg styre bookinger ved å snakke med en assistent på telefonen, i stedet for å klikke deg gjennom et bookingprogram. Du spør «har vi plass til seks på fredag?» eller sier «legg inn Per klokka sju». Det interessante ligger i sikkerheten: assistenten kan se og legge inn bestillinger, men aldri slette, den gjør aldri en endring uten et tydelig ja først, og den har beskjed om å aldri handle på instruksjoner den finner i en e-post eller på en nettside. En liten MCP-server i Next.js, med en mock så den kjører rett ut av boksen.

**[voice-redline](https://github.com/Northorium/voice-redline)** *(offentlig)* hjelper deg å skrive kundemeldinger som høres ut som et menneske, ikke en bedrift eller en AI. Du imiterer ekte setninger i stedet for å følge regler, og en liten mekanisk sjekker fanger robot-tegnene (tankestrek, korporat-fraser, for mange emoji) før teksten går ut. Den kommer med en oppdiktet demo-stemme så den kjører rett ut av boksen, og en lærings-loop som skrubber persondata før noe læres.

**[jobbsok-platform](https://github.com/Northorium/jobbsok-platform)** *(offentlig)* er en personlig jobbsøk-plattform. Automatisk feed fra NAV/Arbeidsplassen filtrert på yrkestaksonomi, Kanban for søknadsløpet, og en Claude-drevet søknadsgenerator med harde anti-mal-regler. Next.js 16, TypeScript, og en klikkbar demo på forsiden.

### I daglig drift (privat kode)

**Bookingsystem** som er i daglig produksjonsbruk. Henvendelser falt tidligere mellom Gmail, kalender og regneark. Nå har hver booking en tydelig status fra første forespørsel til gjennomført besøk, og systemet sjekker ledighet mot Google Calendar og foreslår kundesvar.

**Eget rammeverk for AI-drevet utvikling** er en skill-pack for Claude Code med en fast arbeidsflyt fra idé til ferdig kode, der kvalitetsgaten er en maskinell sjekk og ikke en modell som sier «ser bra ut». Den nekter å slippe gjennom en commit uten en godkjent sjekk for akkurat den versjonen.

### Slik jobber jeg

Små systemer som løser et konkret problem, satt i produksjon tidlig, med automatiske sjekker som gjør at jeg tør å endre dem. AI gjør meg rask, verifiseringen gjør at det holder.

📫 kim.andre.kristensen@gmail.com
