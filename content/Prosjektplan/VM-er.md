
## Virtuelle maskiner 


| VM          | OS         | Rolle                | RAM  | VCPU | Disk  | Begrunnelse                                                                                                                                                                             |
| ----------- | ---------- | -------------------- | ---- | ---- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| gb-fw01     | pfsense    | brannmur             | 1 GB | 1    | 10 GB | pfsense trenger lite ressurser fordi maskinen hovedsakelig skal kontrollere nettverkstrafikk mellom klientnettverket og servernettverket.                                               |
| gb-web01    | ubuntu     | web + app + Database | 3 GB | 2    | 30 GB | Serveren skal kjøre Ubuntu server, Nginx, Node.js, Express og SQlite. Den trenger derfor mer RAM og CPU enn brannmuren. 30GB disk gir plass til OS-et, programvare, database og logger. |
| gb-klient01 | windows 10 | Vanlig ansatt pc     | 4 GB | 2    | 50 GB |                                                                                                                                                                                         |
| gb-admin01  | windows 10 | utvikler pc          | 4 GB | 2    | 50 GB |                                                                                                                                                                                         |
### gb-web01 - Serverarkitektur

gb-web01 skal bruke Ubuntu Server og ha tre funksjoner: webserver, applikasjonsserver og databaseserver.

- Nginx skal brukes til å publisere React-nettsiden.
    
- Node.js og Express skal håndtere applikasjonslogikken og kommunikasjonen med databasen.
    
- SQLite skal brukes til å lagre informasjon om supportsaker.
    

Alle tjenestene skal driftes på samme virtuelle maskin. Dette reduserer ressursbruken og gjør løsningen enklere å administrere.

Serveren plasseres på et eget IP-segment sammen med utviklerklienten, adskilt fra vanlige brukerklienter.



## Navnestandard

Bruk `gb-rolleNN`. `gb` står for virksomheten GrønnBank. Rollen beskriver funksjonen, og `NN` er et tosifret løpenummer innenfor rollen, fra `01`. Eksempelvis er `gb-fw01` første brannmur, `gb-web01` første webserver, `gb-admin01` første klient for utvikling og administrasjon og `gb-klient01` første ordinære ansattklient.

## Nettverksskisse
