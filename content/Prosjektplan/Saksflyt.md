# Oppgave 4 – Saksflyt i GrønnBank brukerstøtte

En vanlig bruker melder inn et problem og får et saksnummer. En support finner saken i oversikten, følger den opp og avslutter den når problemet er løst. Support kan også registrere saker. Saksoversikten viser også avsluttede saker.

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

Hvis supporteren ser at saken er åpen i applikasjonen kan en sak gå fra **Åpen** til **Pågår** og deretter til **Avsluttet**.


