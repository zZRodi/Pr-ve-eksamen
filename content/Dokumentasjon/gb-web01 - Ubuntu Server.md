# Installasjon av Ubuntu Server på gb-web01

**Dato** 30. november 2026  
**Prosjekt** GrønnBank AS, Ski

`gb-web01` er den virtuelle serveren som skal drifte brukerstøttesystemet. Se [[gb-web01|utrullingsplanen]] for de planlagte applikasjonstjenestene og [[IP-adresser]] for nettverksoversikten.

## VM og nettverk

| Innstilling                    | Verdi                                          |
| ------------------------------ | ---------------------------------------------- |
| Virtualisering                 | Oracle VirtualBox                              |
| VM-navn og vertsnavn           | `gb-web01`                                     |
| Ressurser fra utrullingsplanen | 2 vCPU, 3072 MB RAM, 30 GB virtuell disk       |
| Nettverkskort                  | Samme interne VirtualBox nett som pfSense OPT1 |
| IPv4-metode                    | Manuell                                        |
| Subnett                        | `192.168.10.0/28`                              |
| IP-adresse                     | `192.168.10.2`                                 |
| Gateway                        | `192.168.10.1`                                 |
| DNS                            | `192.168.10.1` (pfSense OPT1)                  |
| Søkedomene                     | Tomt                                           |
![[Pasted image 20261202130419.png]]
## Oppsettet til Ubuntu serveren

1. Språket er englesk, men tastaturet er norsk.
2. Serverens nettverkskort er endret til  IPv4 - Manual med tallene i tabellen.
3. Beholdt standard pakkespeil `http://archive.ubuntu.com/ubuntu/`.
4. Disk innstillingene er urørt.
5. Sett Your serverss name til `gb-web01` og opprett den lokale administratorkontoen.
![[66eb2b07-64b2-4fec-84e9-42c91d0ce8c9.png]]
## Pakkespeil


Pakkespeilen og DNS feilen ble fikset ved å, sjekk at Services - DNS Resolver i pfSense er aktiv. Deretter Firewall - Rules - OPT1 tillate DNS fra `192.168.10.2` til `192.168.10.1` på TCP og UDP port 53. Til slutt ga jeg tillatelse til serverens trafikk til pakkespeilet på HTTP eller HTTPS.
