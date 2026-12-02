# Brannmuroppsett for GrønnBank AS

**Dato** 1. desember 2026  
**Oppgave 2** Oppsett og testing av pfSense i VirtualBox  
**Målgruppe** IT-konsulenter som skal sette opp eller feilsøke labben

## Nettverk

| Grensesnitt | Internt nett i VirtualBox | Subnett | Gateway og DNS |
| --- | --- | --- | --- |
| LAN | `gb-klient` | `192.168.20.0/26` | `192.168.20.1` |
| OPT1 | `gb-admin` | `192.168.10.0/28` | `192.168.10.1` |

Ansattklienten `gb-klient01` (`192.168.20.4`) står på LAN. Webserveren `gb-web01` (`192.168.10.2`) og utviklerklienten `gb-admin01` (`192.168.10.3`) står på OPT1. Dermed må ansattklienten gå gjennom pfSense for å nå webserveren.

Regelen for webtilgang ligger på LAN fordi klienten starter forbindelsen der. pfSense slipper automatisk gjennom svaret fra serveren. Utviklerklienten og webserveren ligger på samme nett, så trafikken mellom dem går direkte. Hvis SSH brukes mellom de to, må tilgangen styres på Ubuntu. Se [[IP-adresser]] og [[VM-er]].

![[IP virtualbox.png]]

## Brannmurregler

Reglene ligger under **Firewall → Rules**. Bruk `Pass`, `IPv4` og kildeport `any` for reglene i tabellen. Velg protokoll og målport som vist, og trykk **Save → Apply Changes**.

| Fane | Kilde          | Mål            | Protokoll og målport | Hva regelen brukes til                                                                                                   |
| ---- | -------------- | -------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| LAN  | `LAN subnets`  | `192.168.10.2` | TCP 80               | Ansattklienten kan åpne Nginx. Regelen er vist og testet.                                                                |
| LAN  | `LAN subnets`  | `192.168.20.1` | TCP/UDP 53           | Klienten kan spørre pfSense om DNS. Et tidligere skjermbilde viste `any` som kilde. Sjekk at kilden nå er `LAN subnets`. |
| OPT1 | `192.168.10.2` | `192.168.10.1` | TCP/UDP 53           | Webserveren kan spørre pfSense om DNS.                                                                                   |
| OPT1 | `192.168.10.2` | `any`          | TCP 80               | Webserveren kan nå pakkespeil som bruker HTTP.                                                                           |
| OPT1 | `192.168.10.2` | `any`          | TCP 443              | Planlagt tilgang til pakkekilder som bruker HTTPS. Regelen og en egen HTTPS-test gjenstår å bekrefte.                    |
| OPT1 | `192.168.10.3` | `192.168.10.1` | TCP 443              | Utviklerklienten kan åpne pfSense-panelet.                                                                               |

De brede standardreglene på LAN for IPv4 og IPv6 ble deaktivert. Da sperrer pfSense nye forbindelser som ingen regel tillater. Test innlogging fra `gb-admin01` før du endrer **Anti-Lockout Rule**. Denne regelen kan gi LAN tilgang til panelet.

HTTP på port 80 brukes i labben. Bruk HTTPS før systemet tar imot reelle saker eller innloggingsopplysninger. En regel med `any` som mål lar serveren nå andre nettsteder på samme port. Webtjenesten skal være intern. Sjekk at WAN ikke har en regel eller portvideresending som åpner tjenesten utenfra.


![[LAN-brannmur-regler.png]]


![[OPT-brannmur-regler.png]]

## Hva ble gjort og testet?

Ubuntu fikk først ikke kontakt med pakkespeilet. Etter at DNS og HTTP ble åpnet for webserveren på OPT1, fungerte `sudo apt update`. Nginx ble installert, og en lokal test ga `200 OK`. Deretter ble det satt opp egne regler for web og DNS på LAN.

| Test | Forventet resultat | Faktisk resultat |
| --- | --- | --- |
| Åpne `http://192.168.10.2` fra `gb-klient01`. Test også med `Test-NetConnection 192.168.10.2 -Port 80`. | Nginx-siden åpner, og TCP-testen gir `True`. | «Welcome to nginx!» ble vist, og TCP-testen ga `True` fra `192.168.20.4`. |
| Kjør `nslookup -type=A archive.ubuntu.com 192.168.20.1` fra klienten. | pfSense returnerer IPv4-adresser. | Oppslaget ga adresser etter et tidsavbrudd på to sekunder. |
| Kjør `Test-NetConnection 192.168.20.1 -Port 443` fra klienten. | Klienten får ikke kontakt med pfSense-panelet. | TCP-testen ga `False`. |
| Åpne `https://192.168.10.1` fra `gb-admin01`. | Utviklerklienten kan åpne pfSense-panelet. | Panelet med OPT1-reglene ble vist. |
| Kjør `sudo apt update` på `gb-web01`. | Ubuntu henter pakkelistene fra kildene som er satt opp. | Kommandoen fullførte uten feil. |
| Kjør `ping 192.168.10.2` fra `gb-klient01`. | Ingen svar når ICMP er sperret. | Gjenstår å teste mot webserveren. Den viste ping-testen gjaldt pfSense. |

## Hvis noe slutter å virke

- **Nettsiden åpner ikke.** Kjør `curl -I http://192.168.10.2` på webserveren. Hvis serveren svarer lokalt, sjekk LAN-regelen og se etter blokkerte forsøk på målport 80 under **Status - System Logs også Firewall**. Hvis serveren ikke svarer lokalt, kjør `systemctl status nginx`.
- **DNS gir tidsavbrudd.** Kjør oppslaget på nytt. Sjekk om brannmurloggen viser at port 53 ble blokkert. Se også under **Services - DNS Resolver** om pfSense tar imot DNS-spørringer på riktig grensesnitt.
- **Siste sjekk.** Gå gjennom WAN, Floating og portvideresending. Sjekk også om varselet om standardpassord er fulgt opp, og test innlogging fra `gb-admin01`.
