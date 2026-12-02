# IP-plan – GrønnBank AS, Ski

| Segment | Internt nett i VirtualBox | Subnett | Gateway for VM-ene | DNS for VM-ene |
| --- | --- | --- | --- | --- |
| Servernett | `gb-admin` | `192.168.10.0/28` (`255.255.255.240`) | `192.168.10.1` | `192.168.10.1` |
| Klientnett | `gb-klient` | `192.168.20.0/26` (`255.255.255.192`) | `192.168.20.1` | `192.168.20.1` |

| VM eller grensesnitt | Segment | Statisk IPv4 |
| --- | --- | --- |
| `gb-fw01` – OPT1 (pfSense) | Servernett | `192.168.10.1/28` |
| `gb-web01` | Servernett | `192.168.10.2/28` |
| `gb-admin01` | Servernett | `192.168.10.3/28` |
| `gb-fw01` – LAN (pfSense) | Klientnett | `192.168.20.1/26` |
| `gb-klient01` | Klientnett | `192.168.20.4/26` |

pfSense ruter mellom segmentene og fungerer som standard gateway for VM-ene. Planen bruker DNS Resolver i pfSense på LAN og OPT1. Verifiser at begge grensesnittene svarer på DNS.

Alle adaptere på samme interne VirtualBox-nett må bruke navnet som står i tabellen.

Se [[VM-er]] for nettverksskisse og navnestandard.
