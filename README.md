# ConectLab EB104 – module comune pe familii (HA, CE, PX, …) și proiecte (CL-P)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24411945.svg)](https://doi.org/10.5281/zenodo.24411945)

Aplicații interactive HTML folosite de mai multe discipline și ca pas de început pentru lucrările de licență și disertație. UPB, Facultatea de Inginerie Electrică.

Portal: https://argatuflorin.github.io/CONECTLAB/

## HA · Home Assistant

| Cod | Modul | Aplicație |
|---|---|---|
| HA01 | Instalarea Home Assistant (Raspberry Pi · VMware Workstation · Proxmox VE) | [CONECTLAB_HA01_Instalare_Home_Assistant_v1.1.html](https://argatuflorin.github.io/CONECTLAB/HA01/CONECTLAB_HA01_Instalare_Home_Assistant_v1.1.html) |
| HA02 | Apps esențiale Home Assistant (MQTT, ESPHome, InfluxDB, Grafana, Node-RED, DuckDNS, Tailscale, WireGuard) | [CONECTLAB_HA02_Apps_Esentiale_Home_Assistant_v1.0.html](https://argatuflorin.github.io/CONECTLAB/HA02/CONECTLAB_HA02_Apps_Esentiale_Home_Assistant_v1.0.html) |
| HA03 | Home Assistant pe laptop și Growatt SPF prin Modbus RS485 (convertor USB / Waveshare ESP32-S3-RS485-CAN), fără Solar Assistant | [CONECTLAB_HA03_HA_Laptop_Growatt_Modbus_v1.2.html](https://argatuflorin.github.io/CONECTLAB/HA03/CONECTLAB_HA03_HA_Laptop_Growatt_Modbus_v1.2.html) |
| HA04 | Citirea valorilor pe 32 de biți prin Modbus (două registre de 16 biți, U_DWORD / U_DWORD_R) – cazul luxmetrului RS485, SIERA B | [CONECTLAB_HA04_Citire_Modbus_32biti_v1.3.html](https://argatuflorin.github.io/CONECTLAB/HA04/CONECTLAB_HA04_Citire_Modbus_32biti_v1.3.html) |

## CE · Calitatea energiei și protecții

| Cod | Modul | Aplicație |
|---|---|---|
| CE01 | Protecție diferențială, măsură și IoT local (Sinotimer SVP-688W) – din proiectul CL-P01 | [CONECTLAB_CE01_Protectie_Diferentiala_Masura_IoT_v1.0.html](https://argatuflorin.github.io/CONECTLAB/CE01/CONECTLAB_CE01_Protectie_Diferentiala_Masura_IoT_v1.0.html) |

## PX · Proxmox și virtualizare

| Cod | Modul | Aplicație |
|---|---|---|
| PX01 | Instalarea Proxmox VE pe un mini-PC (Dell OptiPlex 3060 Micro): stick, BIOS, IP fix, surse de actualizare, upgrade în fundal – instalare reală, cu probleme rezolvate | [CONECTLAB_PX01_Instalare_Proxmox_VE_v1.0.html](https://argatuflorin.github.io/CONECTLAB/PX01/CONECTLAB_PX01_Instalare_Proxmox_VE_v1.0.html) |
| PX02 | Acces la distanță redundant cu Tailscale: al doilea subnet router într-un container Proxmox, cu test de failover real | [CONECTLAB_PX02_Tailscale_Router_Redundant_v1.0.html](https://argatuflorin.github.io/CONECTLAB/PX02/CONECTLAB_PX02_Tailscale_Router_Redundant_v1.0.html) |

## Proiecte ConectLab (CL-P)

| Cod | Proiect | Aplicație |
|---|---|---|
| CL-P01 | Sinotimer SVP-688W local, fără cloud | [CONECTLAB_CL-P01_Sinotimer_Local_v1.0.html](https://conectlab-upb.github.io/ConectLab-01-Sinotimer-Local/CONECTLAB_CL-P01_Sinotimer_Local_v1.0.html) |
| CL-P01 | Rezolvarea aplicată în EB104 (17–18.11.2026) – raport de implementare | [CONECTLAB_CL-P01_Sinotimer_Raport_implementare_v1.2.html](https://conectlab-upb.github.io/ConectLab-01-Sinotimer-Local/CONECTLAB_CL-P01_Sinotimer_Raport_implementare_v1.2.html) |

Aplicațiile rulează local în browser; nu transmit date și nu trimit note.

Codurile vechi M01–M03 (folderele M0x/) redirecționează automat către HA01–HA03; modulele noi primesc direct coduri pe teme (HA04, CE01, PX01, PX02…).

<!-- licenta-citare -->
## Licență și citare

© 2026 Florin-Ciprian Argatu ([ORCID 0000-0003-0606-6273](https://orcid.org/0000-0003-0606-6273)) și Felix-Constantin Adochiei ([ORCID 0000-0001-8176-0113](https://orcid.org/0000-0001-8176-0113)), ConectLab EB104 – Universitatea Națională de Știință și Tehnologie POLITEHNICA București, Facultatea de Inginerie Electrică.

Materialul este publicat sub licența [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): poate fi distribuit cu citarea autorilor, doar în scop necomercial și fără versiuni modificate. Detalii în [`LICENSE`](LICENSE).

**Citare:** folosiți butonul *Cite this repository* (dreapta sus, generat din [`CITATION.cff`](CITATION.cff)). DOI permanent (Zenodo, toate versiunile): [10.5281/zenodo.24411945](https://doi.org/10.5281/zenodo.24411945).
