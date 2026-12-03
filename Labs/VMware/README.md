# VMware | Virtuele infrastructuur

**Status:** historische inventaris van de aanwezige VM's en hun virtuele resources. Deze beelden tonen geen volledige securitybaseline. **PUBLIC; opnieuw gesaneerd op 3 december 2026** (zie *Publicatierisico* onderaan).

## Bewijs per VM

De bewijsgalerijen per VM staan als submap in deze map:

| VM / onderdeel | Galerij |
|---|---|
| pfSense | [pfSense](pfSense/) |
| Ubuntu Server & Cockpit | [Linux](Linux/) |
| GNS3 & Wireshark | [GNS3](GNS3/) |
| Windows Server 2025 | [Windows Server 2025](<Windows Server 2025/>) |
| Windows 11 Client | [Windows 11 Client](<Windows 11 Client/>) |
| FUXA / OT-SCADA | [FUXA](FUXA/) |
| OpenPLC Runtime | [OpenPLC](OpenPLC/) |

## 1. Ubuntu Server

Ubuntu-VM, resourceprofiel en meerdere virtuele netwerkadapters.

![VMware Ubuntu Server](01-Ubuntu-Server.png)

## 2. pfSense Firewall

VM-configuratie en verschillende adapterrollen voor pfSense.

![VMware pfSense Firewall](02-pfSense-Firewall.png)

## 3. GNS3

GNS3-VM met geheugen, processor- en netwerkadapterinstellingen.

![VMware GNS3](03-GNS3-Network-Simulation.png)

## 4. Windows Server

Windows Server 2025-VM met virtuele hardware.

![VMware Windows Server](04-Windows-Server.png)

## 5. Windows 11 Client

Windows 11-VM met geheugen, CPU en virtuele opslag.

![VMware Windows 11 Client](05-Windows-11-Client.png)

## 6. Wazuh | VMware-hardwareconfiguratie

Gesanitized VMware-screenshot van de Wazuh-VM (SIEM/XDR) met **8 GB RAM, 4 virtuele processors, 50 GB schijfruimte** en een netwerkadapter op **LAN Segment**. De VM staat uit op het moment van vastlegging. VM-namen zijn vervangen door generieke LAB-aliassen; de oorspronkelijke hardwarewaarden zijn behouden. **Bewijsstatus: CAPTURED** (VM-inventarisatie, geen bewijs van werkende detectie, agentcommunicatie, netwerkisolatie of securityhardening).

![Wazuh VM | VMware-hardwareconfiguratie, gesanitized](07-Wazuh-VMware-Sanitized.png)

---

**Publicatierisico:** deze afbeeldingen staan reeds **PUBLIC**. Bij de hersanering van 3 december 2026 is elk beeld in deze map en de submappen opnieuw visueel en met tekstherkenning gecontroleerd. Zes beelden kregen extra of sterkere ondoorzichtige maskers: de computernaam (Windows Server 01), een te zwak IP-masker (Windows Server 03), machine-ID, boot-ID en firmwaredatum (Linux 07), een venstertitelbalk (Linux 02) en de naam van de fysieke host in beide GNS3-beelden. Deze maskers dragen alleen neutrale labels (`REDACTED_IP`, `REDACTED_HOST`) en geen assetalias, zodat een eerder zichtbare waarde niet aan een officiële alias wordt gekoppeld. Vijf routinebeelden zijn uit publicatie gehaald (Windows 11 Client 03, 04 en 07; Linux 03 en 04). Elk gepubliceerd beeld heeft onderaan een strook *SANITIZED EVIDENCE*; metadata is verwijderd. Oudere versies van deze beelden blijven in de Git-historie van deze repository staan. Dit is geen formele publicatiegoedkeuring.

**Statusgebruik:** [statuslegenda](../../Governance/STATUSLEGENDA.md).

## 8. FUXA | VM-inventaris en netwerkadapter (4 november 2026)

Sanitized momentopname van de **uitgeschakelde FUXA-VM** in VMware Workstation. De afbeelding toont **2 GB RAM, 2 processors, 20 GB SCSI-opslag**, een **Custom (VMnet8)**-netwerkadapter en aanwezige USB-, audio- en displaydevices. Het gemonteerde ISO-pad en de VM-/hostlabels zijn vervangen door onherleidbare LAB-aliassen. De overige hardwarewaarden zijn **niet gewijzigd**.

![FUXA VM-inventaris met geredigeerde namen en ISO-pad](08-FUXA-VMware-Inventory-Sanitized.png)

**Evidence:** CAPTURED / hardware-inventarisatie. De VM staat op dit vastlegmoment **uit**. Dit beeld bewijst geen werkende FUXA-webinterface, PLC/Modbus-integratie, firewallisolatie of security-hardening. **VMnet8 is een VMware-netwerkselectie, geen bewijs van OT-segmentatie.**


## 9. OpenPLC | VMware-hardware-inventaris (5 november 2026)

Gesaneerde momentopname van de virtuele machine `PLC01` in VMware Workstation. Zichtbaar op het moment van vastlegging: **2 GB RAM, 2 processors, 20 GB SCSI-opslag** en één netwerkadapter op **NAT**. De VM staat **uit** (VMware toont *Power on this virtual machine*). De overige VM-inventaris is buiten beeld gelaten en het lokale CD/DVD-/ISO-pad is onomkeerbaar afgeschermd. Het beeld is voor compacte en veilige publicatie in zwart-wit opgeslagen; de getoonde resourcewaarden zijn niet gewijzigd.

![OpenPLC | gesaneerde VMware-hardware-inventaris](09-OpenPLC-VMware-Inventory-Sanitized.png)

**Bewijsstatus: CAPTURED / configuratie-inventarisatie.** De opname bewijst dat de VM als object met deze virtuele resources bestaat, **niet** dat OpenPLC Runtime werkt, dat PLC-/Modbus-verkeer plaatsvindt, dat FUXA gekoppeld is of dat netwerkisolatie en hardening zijn gevalideerd. **NAT is geen isolatiebewijs.**
