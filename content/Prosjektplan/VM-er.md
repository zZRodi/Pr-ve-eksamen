
## Virtuelle maskiner 


| VM          | OS         | Rolle                | RAM  | VCPU | Disk  | Begrunnelse                                                                                                                                                                                                                                                                                        |
| ----------- | ---------- | -------------------- | ---- | ---- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| gb-fw01     | pfsense    | brannmur             | 1 GB | 1    | 10 GB | pfsense trenger lite ressurser fordi maskinen hovedsakelig skal kontrollere nettverkstrafikk mellom klientnettverket og servernettverket.                                                                                                                                                          |
| gb-web01    | ubuntu     | web + app + Database | 3 GB | 2    | 30 GB | Serveren skal kjøre Ubuntu server, Nginx, Node.js, Express og SQlite. Den trenger derfor mer RAM og CPU enn brannmuren. 30GB disk gir plass til OS-et, programvare, database og logger.                                                                                                            |
| gb-klient01 | windows 10 | Vanlig ansatt pc     | 4 GB | 2    | 50 GB | Maskinen brukes som en vanlig bruker PC for å teste brukerstøttesystemet fra klientnettet. Den har 4 GB RAM og 2 vCPU for å kjøre Windows 10 og nettleseren. Disken på 50 GB gir plass til Windows, oppdateringer og testfiler.                                                                    |
| gb-admin01  | windows 10 | utvikler pc          | 4 GB | 2    | 50 GB | Maskinen brukes som utvikler PC på samme nett som webserveren. Den brukes til å administrere pfSense og teste saksoversikten med supporttilgang. Den har 4 GB RAM og 2 vCPU for å kjøre Windows 10, nettleseren og enkle verktøy. Disken på 50 GB gir plass til Windows, oppdateringer og verktøy. |
### gb-web01 - Serverarkitektur

gb-web01 skal bruke Ubuntu Server og ha tre funksjoner: webserver, applikasjonsserver og databaseserver.

- Nginx skal brukes til å publisere React-nettsiden.
- Node.js og Express skal håndtere applikasjonslogikken og kommunikasjonen med databasen.
- SQLite skal brukes til å lagre informasjon om supportsaker.

Alle tjenestene skal kjøre på samme virtuelle maskin. Fordi det reduserer ressursbruken og gjør løsningen enklere.

Serveren plasseres på et eget IP-segment sammen med utviklerklienten, skilt fra vanlige brukerklienter.



## Navnestandard

Bruker `gb-rolleNN`. `gb` som står for GrønnBank. Rollen beskriver funksjonen, og `NN` er et nummeret for rollen, fra `01`. Eksempelvis er `gb-fw01` første brannmur, `gb-web01` første webserver, `gb-admin01` første klient for utvikling og administrasjon.

## Nettverksskisse

![[nettverkskisse.png]]