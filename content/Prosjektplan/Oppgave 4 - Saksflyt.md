# Oppgave 4 – Saksflyt i GrønnBank brukerstøtte

En vanlig bruker melder inn et problem og får et saksnummer. En supportmedarbeider finner saken i oversikten, følger den opp og avslutter den når problemet er løst. Support kan også registrere saker. Saksoversikten viser også avsluttede saker.

```mermaid
flowchart TD
    A["Bruker eller support registrerer tittel og beskrivelse"] --> B["Åpen · saken får et saksnummer"]
    B --> C["Support tar saken under behandling"]
    C --> D["Pågår · support undersøker og oppdaterer saken"]
    D --> E{"Er problemet løst?"}
    E -- Nei --> D
    E -- Ja --> F["Support lagrer status Avsluttet"]
    F --> G["Saken vises i oversikten med avslutningstidspunkt"]
```

| Steg | Hva brukeren eller supportmedarbeideren gjør | Hva systemet gjør |
| --- | --- | --- |
| Registrer | Vanlig bruker velger **Send inn sak**. Support kan også registrere saken med **Opprett sak**. | Kontrollerer at begge feltene er fylt ut, tildeler ID og lagrer saken som **Åpen**. |
| Behandle | Velger **Rediger**, setter status til **Pågår** og oppdaterer tittel eller beskrivelse etter behov. | Lagrer endringene og viser oppdatert status i oversikten. |
| Følg opp | Undersøker problemet og fortsetter arbeidet hvis det fortsatt er uløst. | Saken forblir **Pågår** til support endrer status. |
| Avslutt | Velger **Avsluttet** når problemet er løst og lagrer endringen. | Lagrer avslutningstidspunktet og beholder saken i oversikten. Saken kan ikke redigeres videre. |

«Er problemet løst?» er en vurdering supportmedarbeideren gjør. I applikasjonen kan en sak gå fra **Åpen** til **Pågår** og deretter til **Avsluttet**.

## Hva skjer på webserveren?

**Veien til databasen** går fra nettleseren via Nginx og Express til SQLite. Når en ansatt åpner siden fra `gb-klient01`, går trafikken gjennom pfSense til Nginx på `gb-web01` (`192.168.10.2`, port 80). Nginx leverer React-siden fra `/var/www/gronnbank-support`. Når React sender en forespørsel til en adresse som starter med `/api/`, sender Nginx den videre til Express på `127.0.0.1:3000`. Den adressen betyr at Express kjører lokalt på samme server.

| Handling | Hva som skjer på serveren |
| --- | --- |
| **Registrer saken** | React sender tittel og beskrivelse med `POST /api/saker`. Express sjekker at begge feltene er fylt ut og innenfor lengdegrensene. Hvis alt er gyldig, legger Express inn en rad i SQLite-tabellen `saker`. Raden får en unik ID, status **Åpen** og tidspunkt for opprettelse. Express svarer med **201 Created**, og den ansatte får se saksnummeret. Hvis feltene er ugyldige, svarer Express med **400** uten å lagre en rad. |
| **Finn saken i oversikten** | Når support åpner siden fra `gb-admin01`, ber React om listen med `GET /api/saker`. Express sjekker klientens IP-adresse, som Nginx sender videre. Servernettet `192.168.10.0/28` har supporttilgang i labben. Express leser listen fra SQLite og gir den tilbake til React. Vanlige klienter på `gb-klient` får **403** ved forsøk på å hente listen, men kan fortsatt melde inn en sak. |
| **Endre eller avslutt saken** | React sender endringene med `PATCH /api/saker/:id`. ID-en forteller Express hvilken rad som skal endres. Express sjekker supporttilgangen og at statusendringen er lov. En sak kan gå fra **Åpen** til **Pågår** og deretter til **Avsluttet**. SQLite oppdaterer samme rad og tidspunktet for siste endring. Ved avslutning lagres også avslutningstidspunktet. |
| **Last inn siden på nytt** | React ber Express om listen på nytt. Express leser sakene fra den samme SQLite-filen, også de avsluttede. Support ser dermed status og avslutningstidspunkt etter at siden eller Express er startet på nytt. |

### Hvor blir opplysningene lagret?

På `gb-web01` ligger databasen i **`/var/lib/gronnbank-support/saker.sqlite`**. Express får filstien fra innstillingen `DATABASE_PATH` i systemd-tjenesten `gronnbank-support`. I tabellen `saker` har hver rad saksnummer, tittel, beskrivelse, status og tidspunktene for opprettelse og siste endring. Feltet for avslutningstidspunkt fylles ut når saken avsluttes. Tidspunktene lagres i UTC.

React viser dataene i nettleseren, mens SQLite-filen på serveren gjør at de blir værende når siden lukkes eller Express starter på nytt. Databasefilen ligger utenfor mappen Nginx bruker til nettsiden. Det gjør også at du kan publisere en ny React-versjon uten å overskrive sakene.

## Eksempel

En ansatt melder inn at VPN ikke fungerer, skriver en kort beskrivelse av feilen og får et saksnummer. Support finner saken i oversikten. Saken vises som **Åpen**. Når support begynner å feilsøke, endres status til **Pågår**. Support oppdaterer beskrivelsen med det de finner. Når tilgangen fungerer igjen, lagres saken som **Avsluttet**. Support kan senere finne saken og avslutningstidspunktet i oversikten.

Se [[gb-web01 - Brukerstøttesystem]] for installasjonen og bekreftede testresultater.

