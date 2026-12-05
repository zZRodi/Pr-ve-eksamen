# Installasjon og nettverksoppsett for gb-klient01

**Dato** 30. november 2026  
**Prosjekt** GrønnBank AS, Ski

`gb-klient01` er en Windows-VM som skal være en vanlig bruker. Den skal brukes til å teste brukerstøttesystemet fra klientnettet. Klientnettet `192.168.20.0/26` og servernettet `192.168.10.0/28` er koblet sammen via pfSense. Se [[VM-er]] og [[IP-adresser]].

## VM-oppsett

| Innstilling                            | Verdi                                                     |
| -------------------------------------- | --------------------------------------------------------- |
| Virtualisering                         | Oracle VirtualBox                                         |
| VM-navn og planlagt Windows-maskinnavn | `gb-klient01`                                             |
| Operativsystem                         | Windows 10. (home)                                        |
| Ressurser ifølge VM-planen             | 2 vCPU, 4 GB RAM, 50 GB virtuell disk                     |
| Nettverkskort                          | Samme interne VirtualBox-nett som pfSense sitt LAN(`em1`) |

## Windows-installasjon

1. Opprett VM-en med ressursene i tabellen, koble til Windows ISO-en og start den manuelle installasjonen.
2. Velg **Egendefinert installasjon** og velg den ledige plassen på den virtuelle disken. pass på diskstørrelsen før du går videre.
3. Velg norsk tastaturoppsett. På skjermen **Hvem skal bruke denne PC-en?**  `gb-klient01` ble brukt som navn på den første lokale kontoen. gi passord under installasjonen.
4. Velg **Nei** for valgfrie personvernfunksjoner og det laveste tilgjengelige nivået for diagnosedata. Fullfør stegene til skrivebordet vises.

## Statisk IPv4

Trykk **Win + R**, skriv `ncpa.cpl` og trykk **Enter**. Åpne **Egenskaper** for Ethernet-kortet som er koblet til klientnettet. Velg **Internet Protocol Version 4 (TCP/IPv4) - Egenskaper**, og skriv inn ip-adressene manuelt. (Du kan også finne ethernetkortet ved å gå inn på kontroll panelen)

| Felt | Verdi |
| --- | --- |
| IP-adresse | `192.168.20.4` |
| Subnettmaske | `255.255.255.192` (prefikslengde `26`) |
| Standard gateway | `192.168.20.1` |
| Foretrukket DNS | `192.168.20.1` |
| Alternativ DNS | Tomt |

![[statisk-ip-til-klient01.png]]
![[statisk-ip-til-klient01 1.png]]

Admin har derimot en annen statisk ip-adresse:

![[statisk-ip-til-admin01.png]]

## Kontroll etter oppsett

| Kontroll        | Forventet resultat                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| `ipconfig /all` | Ethernet-kortet viser `192.168.20.4`, masken `255.255.255.192` og `192.168.20.1` som gateway og DNS. |


![[ipconfig-på-klient01.png]]


til Admin:

![[ipconfig-på-admin01.png]]