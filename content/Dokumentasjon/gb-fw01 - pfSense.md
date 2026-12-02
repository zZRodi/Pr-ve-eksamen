# Brannmuroppsett for GrønnBank AS

**Dato** 1. desember 2026  
**Oppgave 2** Oppsett og testing av pfSense i VirtualBox  

## Nettverk

| Grensesnitt | Internt nett i VirtualBox | Subnett | Gateway og DNS |
| --- | --- | --- | --- |
| LAN | `gb-klient` | `192.168.20.0/26` | `192.168.20.1` |
| OPT1 | `gb-admin` | `192.168.10.0/28` | `192.168.10.1` |

Ansattklienten `gb-klient01` (`192.168.20.4`) står på LAN. Webserveren `gb-web01` (`192.168.10.2`) og utviklerklienten `gb-admin01` (`192.168.10.3`) står på OPT1.

Regelen for webtilgang ligger på LAN fordi klienten starter forbindelsen der. pfSense slipper automatisk gjennom svaret fra serveren. Utviklerklienten og webserveren ligger på samme nett, så trafikken mellom dem går direkte. Hvis SSH brukes mellom de to, må tilgangen styres på Ubuntu. Se [[IP-adresser]] og [[VM-er]].

![[IP virtualbox.png]]

## Brannmurregler

Reglene ligger under **Firewall → Rules**. Bruk `Pass`, `IPv4` og kildeport `any` for reglene i tabellen. Velg protokoll og målport som vist, og trykk **Save → Apply Changes**.

| Fane | Kilde          | Mål            | Protokoll og målport | Hva regelen brukes til                                                                       |
| ---- | -------------- | -------------- | -------------------- | -------------------------------------------------------------------------------------------- |
| LAN  | `LAN subnets`  | `192.168.10.2` | TCP 80               | Ansattklienten kan åpne Nginx. Regelen er vist og testet.                                    |
| LAN  | `LAN subnets`  | `192.168.20.1` | TCP/UDP 53           | Klientnettet kan bruke pfSense til DNS. Kilden er `LAN subnets`, og målet er `192.168.20.1`. |
| OPT1 | `192.168.10.2` | `192.168.10.1` | TCP/UDP 53           | Webserveren kan spørre pfSense om DNS.                                                       |
| OPT1 | `192.168.10.2` | `any`          | TCP 80               | Webserveren kan nå pakkespeil som bruker HTTP.                                               |
| OPT1 | `192.168.10.2` | `any`          | TCP 443              | Tillat HTTPS fra gb-web01 til pakkekilder                                                    |
| OPT1 | `192.168.10.3` | `192.168.10.1` | TCP 443              | Utviklerklienten kan åpne pfSense-panelet.                                                   |

Standardreglene som ga LAN bred tilgang, ble slått av for både IPv4 og IPv6. Nå slipper pfSense bare gjennom nye forbindelser som en regel tillater.

I labben bruker nettsiden HTTP på port 80. Hvis systemet skal brukes med ekte saker eller passord, må det bruke HTTPS for å kryptere trafikken.

Når målet i en brannmurregel er `any`, kan webserveren koble seg til alle adresser på den porten regelen åpner.


![[LAN-brannmur-regler.png]]


![[OPT-brannmur-regler.png]]

## Hva ble gjort og testet?

Ubuntu fikk først ikke kontakt med pakkespeilet. Etter at DNS og HTTP ble åpnet for webserveren på OPT1, fungerte `sudo apt update`. Nginx ble installert, og en lokal test ga `200 OK`. Deretter ble det satt opp egne regler for web og DNS på LAN.

| Test                                                                                                    | Forventet resultat                                      | Faktisk resultat                                                        |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------- |
| Åpne `http://192.168.10.2` fra `gb-klient01`. Test også med `Test-NetConnection 192.168.10.2 -Port 80`. | Nginx siden åpner, og TCP testen gir `True`.            | Welcome to nginx! ble vist, og TCP testen ga `True` fra `192.168.20.4`. |
| Kjør `nslookup -type=A archive.ubuntu.com 192.168.20.1` fra klienten.                                   | pfSense returnerer IPv4-adresser.                       | Fikk adresser etter et tidsavbrudd på to sekunder.                      |
| Kjør `Test-NetConnection 192.168.20.1 -Port 443` fra klienten.                                          | Klienten får ikke kontakt med pfSens panelet.           | TCP-testen ga `False`.                                                  |
| Åpne `https://192.168.10.1` fra `gb-admin01`.                                                           | Utviklerklienten kan åpne pfSense panelet.              | Panelet med OPT1-reglene ble vist.                                      |
| Kjør `sudo apt update` på `gb-web01`.                                                                   | Ubuntu henter pakkelistene fra kildene som er satt opp. | Kommandoen fullførte uten feil.                                         |
| Kjør `ping 192.168.10.2` fra `gb-klient01`.                                                             | Ingen svar når ICMP er sperret.                         | får ikke svar                                                           |
