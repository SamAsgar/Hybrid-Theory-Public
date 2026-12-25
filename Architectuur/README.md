# Architectuur | Hybrid-Theory

**Bijgewerkt:** 25 december 2026 (adresweergave); inhoudelijke stand 9 december 2026 · **Bron:** [publieke mastertestmatrix](../Labs/MASTER-TEST-MATRIX.csv) van 9 december, gedateerde sessielogs en gesaneerde evidence. Diagram B behoudt het doelontwerp van 5 november met statusnotities van 9 december · **Weergave:** gesaneerd, met synthetische adressen en officiële aliassen.

Diagram A toont de bestaande labarchitectuur en de afzonderlijke FORGE-cloud. Diagram B toont het doelontwerp HT-C-010. Adressen worden getoond als **synthetische adressen** met de **officiële alias** ernaast, bijvoorbeeld `10.84.70.13/24` (`PLC01_OT_IP`). Interne IPv4-adressen komen uit het documentaire blok `10.84.0.0/16`, internetadressen uit `203.0.113.0/24` en MAC-adressen uit `00:00:5E:00:53:00` t/m `00:00:5E:00:53:FF`. Synthetische adressen zijn geen werkelijke labwaarden en worden in geen enkel labsysteem gebruikt. Prefixen, subnetrelaties, gateways, DHCP-, NAT- en firewallrelaties, poorten en testuitkomsten zijn behouden. De werkelijke waarden en de vertaling blijven privé. Gesaneerde schermafbeeldingen tonen alleen aliassen of maskers, nooit synthetische adressen. Zie het [synthetische adresplan](#12-synthetisch-adresplan-sna).

## 0. In één oogopslag — eenvoudige topologie

Een vereenvoudigd overzicht voor wie snel wil zien hoe het lab is opgebouwd: één labhost, pfSense als centrale firewall, de zones WAN-SIM, MGMT, LAB en OT, het losstaande GNS3-testnet en de afzonderlijke FORGE-cloud. De labadressen zijn synthetisch. Details en teststatus staan in A1–A4.

![Hybrid-Theory — eenvoudige netwerktopologie: labhost, pfSense, zones WAN-SIM, MGMT, LAB en OT, het losstaande GNS3-testnet en de afzonderlijke FORGE-cloud, stand 9 december 2026](diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-12-09.svg)

*Figuur 0.* Illustratie, geen testbewijs. [SVG](diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-12-09.svg) · [PNG, hoge resolutie](diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-12-09.png)

## 1. Diagram A — huidige geïmplementeerde architectuur (9 december 2026)

Diagram A bestaat uit vier delen. Alle vier zijn **architectuurillustraties** van gedateerde registraties. A1 toont per interface het synthetische IPv4- en MAC-adres met de officiële alias. A2 en A3 tonen adressen waar die voor de stroom nodig zijn. A4 toont synthetische waarden voor het FORGE-subnet, de VM en de thuisverbinding.

**A1 · Topologie en zones:** thuisnetwerk, labhost, pfSense-interfaces en de componenten per zone.

![Hybrid-Theory — diagram A1: topologie en zones met synthetische adressen en officiële aliassen, stand 9 december 2026](diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-12-09.svg)

*Figuur 1a.* [SVG](diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-12-09.svg) · [PNG, hoge resolutie](diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-12-09.png)

**A2 · Beheerpaden en OT-zonegrens:** per verkeersstroom de bron, het controlepunt op pfSense, het doel, de configuratie en de gescopeerde teststatus tot en met 5 december.

![Hybrid-Theory — diagram A2: beheerpaden en OT-zonegrens per verkeersstroom, stand 9 december 2026](diagrammen/HT-ARCHITECTUUR-A2-BEHEER-EN-ZONEGRENZEN-PUBLIC-2026-12-09.svg)

*Figuur 1b.* [SVG](diagrammen/HT-ARCHITECTUUR-A2-BEHEER-EN-ZONEGRENZEN-PUBLIC-2026-12-09.svg) · [PNG, hoge resolutie](diagrammen/HT-ARCHITECTUUR-A2-BEHEER-EN-ZONEGRENZEN-PUBLIC-2026-12-09.png)

**A3 · Teststatus, acceptatie en legenda:** overzicht van relevante F-tests, AC05- en herstelstatus, en legenda.

![Hybrid-Theory — diagram A3: teststatus, acceptatie en legenda, stand 9 december 2026](diagrammen/HT-ARCHITECTUUR-A3-TESTSTATUS-PUBLIC-2026-12-09.svg)

*Figuur 1c.* [SVG](diagrammen/HT-ARCHITECTUUR-A3-TESTSTATUS-PUBLIC-2026-12-09.svg) · [PNG, hoge resolutie](diagrammen/HT-ARCHITECTUUR-A3-TESTSTATUS-PUBLIC-2026-12-09.png) · Dezelfde inhoud in één groot overzicht: [SVG](diagrammen/HT-ARCHITECTUUR-A-HUIDIG-PUBLIC-2026-12-09.svg) · [PNG](diagrammen/HT-ARCHITECTUUR-A-HUIDIG-PUBLIC-2026-12-09.png)

**A4 · FORGE cloud- en AI-runtime:** afzonderlijke cloudomgeving (M05 × M07). De beschikbare documentatie vermeldt geen VPN, peering, Azure Arc of hybride koppeling. Integrale bereikbaarheid tussen FORGE en de labzones blijft ongetest. Geplande onderdelen zijn grijs en gestippeld.

![Hybrid-Theory — diagram A4: FORGE cloud- en AI-runtime, stand 9 december 2026](diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.svg)

*Figuur 1d.* [SVG](diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.svg) · [PNG, hoge resolutie](diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.png)

**Wat de figuur laat zien:**

- **Eén VMware-host, vier netwerken achter pfSense:** WAN-SIM (VMware NAT), MGMT (host-only beheer), LAB en OT. Alle vier zijn **IMPLEMENTED**.
- **FUXA01 praat rechtstreeks met PLC01** via Modbus TCP/502. Beide staan in hetzelfde OT-subnet, dus dit verkeer loopt niet via de pfSense-router en zegt niets over de grens naar andere zones.
- **Fysieke grens:** de labhost staat in het thuisnetwerk, dat buiten de labscope valt. WAN-SIM gaat via VMware NAT en de fysieke uplink naar buiten; NAT is geen isolatiegarantie.
- **Beheerpad:** via het host-only segment bereikt de aangewezen bron `10.84.30.5` (`PFSENSE_MGMT_IP`). De bronbeperkte LAN-forwards betreffen OpenPLC-web, FUXA-web, het Wazuh-dashboard en tijdelijke FUXA-SSH. F13–F15 blokkeerden drie directe PLC-verbindingen vanaf een vervangende beheer-VM. Formele bronacceptatie en bewijsreview blijven **PENDING**.
- **Zonegrens OT (gescopeerd, 20 november):** LAB→PLC01 (F09–F12) en OT→beheer, firewall en externe HTTP (F16–F19) zijn met gelogde blokkades **TESTED / scoped PASS**. De historische externe DNS- en NTP-proeven zijn geblokkeerd (F20/F21, **DESIGN-CONFIRM**). F20-CFG registreert een PLC zonder resolver. F21-POS documenteert geslaagde tijdsynchronisatie met pfSense OT voor één HMI en één meetmoment. F22/F23 behouden **NO-ROUTE-VERIFIED** voor de historische proeven. F22-OBS/F23-OBS leggen link-local IPv6 zonder default-route in de bekeken OT-opstelling vast. Firewallhandhaving blijft open. Op 21 november kreeg F24 voor TCP/502 en TCP/8080 **scoped PASS**.
- **Wazuh:** P2 bevestigt TCP/1514 van HMI naar SIEM en gerichte blokkades op de drie geteste andere poorten. De agent was in de P5-sessie geauthenticeerd verbonden. Bewijsimport is voltooid. Registratie, rebootpersistentie, P6 en AC05-acceptatie blijven open. Suricata IDS (AC08) en GNS3-schaaluitwerking (AC06) blijven **PLANNED**.
- **Het GNS3-testnet staat los** van pfSense en het thuisnetwerk.
- **M04-CORE is IN PROGRESS:** AC01–AC03 historisch **scoped PASS**; AC04 (integrale segmentatie), AC05 en AC07 (volledige allow/deny-matrix) **PENDING**; AC06 en AC08 **PLANNED**.

De verkeersstromen met hun teststatus staan in [Netwerkontwerp §1.1](NETWERKONTWERP.md#11-huidige-verkeersstromen-stand-9-december-2026).

### 1.1 Componenten, zones en officiële aliassen

| Component | Zone / netwerk | Synthetisch IPv4 (alias) | Synthetische MAC (alias) | Status |
|---|---|---|---|---|
| pfSense WAN | WAN-SIM (VMware NAT) | `10.84.20.141` (`PFSENSE_WAN_IP`) | `00:00:5E:00:53:83` (`PFSENSE_WAN_MAC`) | **IMPLEMENTED** |
| pfSense LAN / MGMT | MGMT (host-only) | `10.84.30.5` (`PFSENSE_MGMT_IP`) | `00:00:5E:00:53:EB` (`PFSENSE_MGMT_MAC`) | **IMPLEMENTED**; webbeheer PASS binnen scope |
| pfSense LAB | LAB | `10.84.40.1` (`PFSENSE_LAB_GW_IP`) | `00:00:5E:00:53:1D` (`PFSENSE_LAB_GW_MAC`) | **IMPLEMENTED**; Kea DHCPv4 TESTED (1 nov.) |
| pfSense OT | OT | `10.84.70.1/24` (`PFSENSE_OT_IP`) | `00:00:5E:00:53:57` (`PFSENSE_OT_MAC`) | **IMPLEMENTED** (8 nov.); geen upstream-gateway; gelogde OT-ingressblokkades F16–F19 scoped PASS (20 nov.) |
| PLC01 (OpenPLC) | OT | `10.84.70.13/24` (`PLC01_OT_IP`) | `00:00:5E:00:53:BC` (`PLC01_OT_MAC`) | **IMPLEMENTED**; runtime en Modbus TCP/502 TESTED (15 nov.); RUN-autostart na correctie TESTED / scoped PASS (19 nov.) |
| FUXA01 (SCADA/HMI) | OT | `10.84.70.24/24` (`FUXA01_OT_IP`) | `00:00:5E:00:53:3D` (`FUXA01_OT_MAC`) | **IMPLEMENTED**; HMI en Modbus-verbinding TESTED (15 nov.); START→STOP met PLC-readback TESTED / scoped PASS (19 nov.) |
| Windows Server 2025 (DC01) | LAB | `10.84.40.14/24` (`DC01_LAB_IP`) | `00:00:5E:00:53:87` (`DC01_LAB_MAC`), niet gemeten | AD DS/DNS TESTED (1 nov.); adres **TWIJFEL** |
| Windows 11 (CLIENT01) | LAB | `10.84.40.120` (`CLIENT01_DHCP_IP`, lease 1 nov. en 16 dec.); `10.84.40.121` (lease 20 nov.) | `00:00:5E:00:53:1E` (`CLIENT01_LAB_MAC`) | DHCP-lease; domeinclient TESTED (1 nov.); LAB-testbron F09–F12 (20 nov.), leasebinding open |
| Ubuntu(-beheer-VM), LAB-interface | LAB | `10.84.40.14/24` (`LAB_NET_IP`) | `00:00:5E:00:53:B9` (`LAB_NET_MAC`), niet gemeten | bronalias bij de LAN-proef waargenomen, identiteits- en overlapreview open |
| Ubuntu(-beheer-VM), beheerinterface | MGMT | `10.84.30.16/24` (`MGMT_NET_IP`) | `00:00:5E:00:53:55` (`MGMT_NET_MAC`), niet gemeten | Cockpit PASS (25 okt.); 21 nov. bereikt pfSense-beheer, testbron F13–F15; identiteitsreview **open** |
| Ubuntu(-beheer-VM), WAN-SIM-interface | WAN-SIM | `10.84.20.140/24` (`NET_02_IP`) | `00:00:5E:00:53:76` (`NET_02_MAC`), niet gemeten | tijdens de managementtests los; daarna tijdelijke F24-testbron die pfSense WAN bereikt; bronalias tijdens de proef bevestigd, adaptereindstand open |
| Wazuh SIEM | LAB | `10.84.40.26/24` (`WAZUH_CURRENT_IP`); vóór 27 nov. DHCP-lease `10.84.40.121/24` (26 nov.) | `00:00:5E:00:53:4F` (`WAZUH_LAB_MAC`) | Vaste adresreservering en gerichte HMI→SIEM-verbinding getest op 27 november. Eén HMI-agent geregistreerd en offline geïnstalleerd, service inactief. [P3/P4-uitvoeringslog](../Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md). |
| GNS3-VM, beheer | MGMT | `10.84.30.141` (`GNS3_MGMT_IP`) | `00:00:5E:00:53:C9` (`GNS3_MGMT_MAC`), niet gemeten | beheer bereikbaar |
| GNS3-VM, NAT-adapter | WAN-SIM | PENDING_CAPTURE (`GNS3_NAT_IP`) | `00:00:5E:00:53:03` (`GNS3_NAT_MAC`), niet gemeten | actuele status NOT VERIFIED |
| GNS3 VPCS PC1 / PC2 | GNS3-testnet (losstaand) | `10.84.40.1/24` (`GNS3_PC1_IP`) / `10.84.40.3` (`GNS3_PC2_IP`) | `00:00:5E:00:53:8A` (`GNS3_PC1_MAC`) / `00:00:5E:00:53:94` (`GNS3_PC2_MAC`) | ARP/ICMP PASS binnen het testnet |
| Beheerbron (VMnet1-adapter van de labhost) | MGMT | `10.84.30.1` (`MGMT_CLIENT_IP`) | `00:00:5E:00:53:CC` (`MGMT_CLIENT_MAC`) | identiteit nog te bevestigen |
| VMnet8-adapter van de labhost | WAN-SIM | `10.84.20.9/24` (`VMNET8_HOST_IP`) | `00:00:5E:00:53:1B` (`VMNET8_HOST_MAC`), niet gemeten | OBSERVED (1 dec.) |
| VMware NAT, DNS-peer | WAN-SIM | `10.84.20.3` (`NET_02_DNS_IP`) | `00:00:5E:00:53:F0` (`NET_02_DNS_MAC`) | vastgelegd 30 okt. |
| VMware NAT, tweede peer | WAN-SIM | `10.84.20.250` (`NET_02_PEER_02_IP`) | 30 okt.: `00:00:5E:00:53:34` (`NET_02_PEER_02_MAC`); rond 8 nov.: `00:00:5E:00:53:6A` (`NET_02_PEER_02_MAC_OBS_02`); 27 nov.: `00:00:5E:00:53:F4` (`NET_02_PEER_02_MAC_OBS_03`) | functie onbekend; wisselende MAC nog niet verklaard |
| Fysieke labhost, wifi-adapter | thuisnetwerk | `10.84.12.25` (`LENOVO_HOST_IP`) | `00:00:5E:00:53:40` (`LENOVO_HOST_MAC`), niet gemeten | OBSERVED (21 nov.); prefixlengte niet vastgelegd |
| Thuisrouter | thuisnetwerk | `10.84.12.1` (`HOME_ROUTER_IP`) | `00:00:5E:00:53:5D` (`HOME_ROUTER_MAC`), niet gemeten | OBSERVED (21 nov.); eigen router van de Project Owner, prefixlengte niet vastgelegd |
| Thuisverbinding, bron van de FORGE-toegangsregel | internet | `203.0.113.61/32` (`HOME_WAN_IP`) | n.v.t. | OBSERVED (7 dec.); adres kan wijzigen |
| FORGE (GPU-VM), netwerkkaart | Azure, FORGE-subnet | `10.84.160.11` (`FORGE_PRIVATE_IP`) | `00:00:5E:00:53:84` (`FORGE_NIC_MAC`), niet gemeten | OBSERVED (7 dec.); dynamisch toegewezen |
| FORGE (GPU-VM), publiek adres | internet | `203.0.113.158` (`FORGE_PUBLIC_IP`) | n.v.t. | OBSERVED (7 dec.) |
| Recoveryserver (M02, historisch ontwerp v0.5.1) | thuisnetwerk | PENDING_CAPTURE (`RECOVERY_MACBOOK_IP`) | `00:00:5E:00:53:75` (`RECOVERY_MACBOOK_MAC`), niet gemeten | **PLANNED** |

**Synthetisch IPv6 link-local.** Alleen voor interfaces waarop een link-local adres is waargenomen.

| Interface | Synthetisch IPv6 (alias) |
|---|---|
| pfSense WAN | `fe80::200:5eff:fe00:5383` (`PFSENSE_WAN_IPV6_LL`) |
| pfSense LAN / MGMT | `fe80::200:5eff:fe00:53eb` (`PFSENSE_MGMT_IPV6_LL`) |
| pfSense LAB | `fe80::200:5eff:fe00:531d` (`PFSENSE_LAB_GW_IPV6_LL`) |
| pfSense OT | `fe80::200:5eff:fe00:5357` (`PFSENSE_OT_IPV6_LL`) |
| PLC01 | `fe80::200:5eff:fe00:53bc` (`PLC01_OT_IPV6_LL`) |
| FUXA01 | `fe80::200:5eff:fe00:533d` (`FUXA01_OT_IPV6_LL`) |
| CLIENT01 | `fe80::84:0:53:1` (`CLIENT01_LAB_IPV6_LL`) |
| Ubuntu(-beheer-VM), LAB | `fe80::200:5eff:fe00:53b9` (`LAB_NET_IPV6_LL`) |
| Ubuntu(-beheer-VM), beheer | `fe80::200:5eff:fe00:5355` (`MGMT_NET_IPV6_LL`) |
| Ubuntu(-beheer-VM), WAN-SIM | `fe80::200:5eff:fe00:5376` (`NET_02_IPV6_LL`) |

**Leesregels:**

- De tabel bevat synthetische adressen en aliasnamen, geen werkelijke waarden. **PENDING_CAPTURE** betekent dat er geen bevestigde IPv4-waarde is; er is dan ook geen synthetisch IPv4-adres.
- **Niet gemeten** betekent dat de echte MAC van die interface niet is vastgelegd. De interface krijgt toch een eigen synthetische MAC, zodat elke interface in de diagrammen herkenbaar is. De echte MAC is nergens uit afgeleid. Deze uitzondering geldt alleen voor MAC.
- **DHCP-leases horen bij een datum.** `CLIENT01_DHCP_IP` had op 20 november een ander adres dan op 1 november en 16 december. Wazuh had op 26 november dezelfde lease als CLIENT01 op 20 november. Daarom staat `10.84.40.121` bij beide, telkens met de leasedatum. Dit is geen gelijktijdig dubbel adres.
- In A2 staat bij F09–F12 het adres van de lease van 20 november, de testdatum. De koppeling tussen lease en testbron blijft open.
- **TWIJFEL:** `LAB_NET_IP` en `DC01_LAB_IP` zijn op verschillende meetdatums met dezelfde waarde vastgelegd; daarom delen ze ook het synthetische adres `10.84.40.14/24`. Gelijktijdig gebruik is niet aangetoond; dit is geen bewezen conflict.
- `PFSENSE_LAB_GW_IP` en `GNS3_PC1_IP` hebben dezelfde waarde in **gescheiden netwerken** (synthetisch beide `10.84.40.1`). Dat wordt pas een conflict als die netwerken worden gekoppeld.
- `10.84.20.143` (`PLC01_TEMP_NAT_IP`) en `10.84.20.142` (`FUXA_TEMP_NAT_IP`) zijn **historische** adressen van vóór de OT-migratie en geen actuele endpoints.
- **TESTED** betekent: getest binnen de genoemde scope en vastgelegd in een gedateerd log. De primaire evidence is niet gepubliceerd.

### 1.2 Synthetisch adresplan (SNA)

Volgens de eigenaarbesluiten [PUB-DEC-004](../Governance/BESLUITENLOG.md#pub-dec-004) (3 december 2026) en [PUB-DEC-005](../Governance/BESLUITENLOG.md#pub-dec-005) (25 december 2026) gebruikt de publieke architectuur vaste documentatiereeksen:

| Soort adres | Synthetische reeks | Herkomst van de reeks |
|---|---|---|
| Intern IPv4 | `10.84.0.0/16` | documentair blok van dit project |
| Internetadres | `203.0.113.0/24` | RFC 5737 |
| MAC | `00:00:5E:00:53:00` t/m `00:00:5E:00:53:FF` | RFC 9542 |
| IPv6 link-local | `fe80::200:5eff:fe00:53xx`, de EUI-64-vorm van de synthetische MAC van dezelfde interface | afgeleid van de MAC-reeks |
| IPv6 link-local, niet van een MAC afgeleid | eigen waarde uit `fe80::84:0:53:0/112` | documentair blok van dit project |

Elk synthetisch IPv4-prefix staat voor precies één werkelijk netwerk; de werkelijke prefixen en de vertaling blijven privé. Een synthetisch derde octet zegt niets over het werkelijke prefix.

| Netwerk | Synthetisch prefix | Status |
|---|---|---|
| WAN-SIM (VMware NAT, pfSense WAN) | `10.84.20.0/24` | **IMPLEMENTED** |
| MGMT (host-only, pfSense LAN) | `10.84.30.0/24` | **IMPLEMENTED** |
| LAB (pfSense LAB, Kea DHCP) | `10.84.40.0/24`, DHCP-pool `10.84.40.120`–`10.84.40.170` | **IMPLEMENTED** |
| GNS3-testnet LAB01 (losstaand) | `10.84.40.0/24`, bewust gelijk aan LAB (dezelfde overlap als werkelijk) | vastgelegd 30 okt.; isolatie **PENDING** |
| OT (pfSense OT, eigen LAN Segment) | `10.84.70.0/24` | **IMPLEMENTED** |
| Wi-Fi-upstream van de labhost (thuisnetwerk) | `10.84.12.x`, prefixlengte niet vastgelegd | buiten labscope |
| IT-servers (HT-C-010) | `10.84.80.0/24` | **PLANNED** |
| IT-clients (HT-C-010) | `10.84.90.0/24` | **PLANNED** |
| Doelontwerpnetwerk zonder zonenaam | `10.84.100.0/24` | **PLANNED** |
| Security (HT-C-010) | `10.84.130.0/24` | **PLANNED** |
| GNS3-zone (HT-C-010) | `10.84.140.0/24` | **PLANNED** |
| Azure, FORGE-subnet | `10.84.160.0/24`; het prefix van het omliggende VNet is niet gepubliceerd | waargenomen 7 dec. |
| Azure `vnet-ht-mgmt` | `10.84.210.0/24` | **PLANNED** |
| Azure `vnet-ht-pc` / `snet-pc-workload` | `10.84.220.0/24` / `10.84.220.0/26` | **PLANNED** |

`PLC01_TEMP_NAT_IP` (`10.84.20.143`) en `FUXA_TEMP_NAT_IP` (`10.84.20.142`) zijn historische WAN-SIM-adressen van vóór de OT-migratie. Hostnamen blijven aliassen. Loopback, de Docker-standaardbridge en algemene RFC 1918-definities zijn ongewijzigd. De fictieve lesvoorbeelden van M05-MINI-01 gebruiken eigen, gemarkeerde RFC 5737-adressen.

## 2. Diagram B — doelarchitectuur HT-C-010

![Hybrid-Theory — diagram B: doelarchitectuur HT-C-010 met zes zones, twee Azure-subscriptions en M02 Phoenix Recovery; ontwerp, niet geïmplementeerd](diagrammen/HT-ARCHITECTUUR-B-DOELONTWERP-PUBLIC-2026-12-09.svg)

*Figuur 2. **Ontwerpillustratie** van de op 5 november 2026 door Sam gevalideerde doelarchitectuur (HT-C-010). Dit is een ontwerpbesluit, geen implementatie en geen test.*

**Beoordeling 20 november:** de CORE C2-resultaten veranderen het onderscheid tussen AS-IS en TO-BE niet. Er zijn geen nieuwe zones, routes of Azure-resources geïmplementeerd. Alleen drie statusnotities in de figuur zijn geactualiseerd (peildatum, de FUXA01→PLC01-deeltest van 19 november en de gerichte LAB→OT-denies); het ontwerp zelf is ongewijzigd.

- **Bestaande netwerken (diagram A):** WAN-SIM, MGMT, LAB en OT zijn **IMPLEMENTED**.
- **HT-C-010-doelzones:** van de zes doelzones bestaat alleen OT al als eigen segment. IT-servers, IT-clients, Security, private services en GNS3 zijn als afzonderlijke zones **PLANNED**; hun systemen staan nu in het LAB of in het losstaande GNS3-testnet.
- **Azure:** de ontwerpbaseline bevat **twee** voorgestelde subscriptions, elk met een eigen VNet. De HT-C-010-resources blijven **PLANNED**. De bestaande FORGE-bouwsteen staat in A4.
- **M02 Phoenix Recovery:** de actuele leidende architectuur is [Foundation V1.0](../Labs/M02-Phoenix-Recovery/README.md): herstel van maximaal vier assets uit twee onafhankelijke, versleutelde providers. De recoveryserver buiten de labzones in diagram B komt uit het historische ontwerp v0.5.1. Geen restore getest. **PLANNED / NOT BASELINED.**

De doelverbindingen staan in [Netwerkontwerp §2](NETWERKONTWERP.md#2-ht-c-010-doelarchitectuur-en-toekomstige-netwerkgrenzen).

## 3. Huidige en geplande onderdelen

| Onderdeel | Bewezen basis | Doel / resterende validatie |
|---|---|---|
| VMware en pfSense | Host met meerdere VM's; pfSense met vier interfaces (WAN, MGMT, LAB, OT); gerichte LAB-, DHCP- en firewallproeven | Integrale segmentatie (AC04) en volledige allow/deny-matrix (AC07) |
| Windows Server en Windows 11 | AD DS, DNS/SRV, domain join, testlogin en GPO binnen afgebakende scope | Hardening, redundantie en herstelbaarheid |
| Ubuntu en Cockpit | Linuxbeheer en beperkte beheertoegang getest | Actuele interfacestatus, private services, optionele Azure Arc-agent |
| Wazuh SIEM | Manager/indexer/dashboard gestart, dashboardlogin bereikt | P5-verbinding op 1 december gezien. Registratie, rebootpersistentie, eventingestie, detectie en eigen Security-zone blijven open |
| GNS3 en Wireshark | Gescheiden VPCS-switch-test met ARP/ICMP | Uitgebreid netwerk, isolatie en routevalidatie |
| FUXA01 en PLC01 (OT) | Beide in OT; na correctie start OpenPLC bij een tweede PLC01-reboot automatisch in RUN-modus; FUXA herverbindt en een START→STOP-cyclus met PLC-readback is op 19 november **TESTED / scoped PASS** | Formele eigenaarreview AC01–AC03, authenticatie/TLS, integrale OT-segmentatie (AC04/AC07) en hersteltest |
| Phoenix Recovery M02 | Foundation V1.0: herstel uit twee onafhankelijke providers ontworpen | Herstelvalidatie, provideronafhankelijkheid en restoretest; **PLANNED / NOT BASELINED** |
| Azure / Entra / Arc | HT-C-010-architectuurvoorstel. Afzonderlijke FORGE-bouwsteen met gescopeerde SSH-, desktop- en runtimeproeven | HT-C-010-deployment, effectieve toegangsregels, negatieve toegangstest, integrale bereikbaarheid, kosten en teardown |

**Bewijsregel:** een geïnstalleerde VM of werkend dashboard is niet automatisch een voltooide securitycontrole. Losse tests gelden alleen binnen hun gedocumenteerde scope.

## 4. Netwerkgrenzen en onzekerheid

De bestaande netwerken WAN-SIM, MGMT, LAB en OT worden uitdrukkelijk **gescheiden** van de geplande IT-, Security-, private-services- en GNS3-zones. De OT-zone is gebouwd, maar haar isolatie is **niet bewezen** zolang AC04 en AC07 openstaan. Een geslaagde verbinding binnen OT is geen bewijs van afscherming naar andere zones.

[Netwerkontwerp](NETWERKONTWERP.md) beschrijft de huidige stromen, de doelverbindingen en de openstaande verificaties. De figuren bevatten geen werkelijke adressen. Ze tonen gesaneerde samenvattingen van firewallregels, NAT-forwards en beheerpaden met synthetische adressen en officiële aliassen, zonder ruwe configuratie, regel-ID's of logregels.

## 4.1. Regressie- en firewallobservaties (19–20 november 2026)

In de private M04-engineeringlogs is een eerste mislukte PLC-autostart vastgelegd, gevolgd door een instellingcorrectie en een geslaagde tweede reboot. FUXA herstelde de Modbus-verbinding en de HMI START→STOP-reeks bereikte de verwachte PLC-statussen (**TESTED / scoped PASS**, formele bewijsreview open). Gerichte LAB→OT-, OT→LAB- en OT→externe-bestemming-blokkeringen zijn met firewalllogs gecorreleerd; beperkt beheer-TCP-bereik is positief getest. Dit zijn geen bewijzen voor alle denkbare paden.

**Openstaande architectuurrisico's:** brede LAN IPv4-/IPv6-allowregels, NAT-/beheeruitzonderingen, IPv6 en alternatieve routes, UDP-egress, verificatie van configuratieback-up en herstelbaarheid. De verkorte testwerkwijze van 20 november verandert de acceptatie-eisen **niet**. [Fase-20-evidence](../Labs/M04-Network-Citadel/M04-Bewijsvoering/20_OT_segmentation_and_regression/README.md) · [Netwerkontwerp](NETWERKONTWERP.md).

De diagrammen van 9 december verwerken de historische CORE C2/C3-proeven, de P5-bewijsimport, de F20–F23-registraties van 4–5 december en de AC09-overdracht. De gekoppelde sessielogs en bewijsindices geven per proef de meetgrenzen.

## 5. Historische figuren

Alle oudere figuren blijven beschikbaar met hun eigen bestandsnaam, peildatum, componenten en teststatus. In december 2026 is alleen de adresweergave omgezet naar synthetische waarden ([PUB-DEC-005](../Governance/BESLUITENLOG.md#pub-dec-005)); dat staat onderaan elke figuur. Een figuur toont het adres dat bij de peildatum hoort. Bestaat er voor die datum geen waarde, dan staat er de geregistreerde waarde van dezelfde interface. Wazuh staat daarom vóór 27 november op de DHCP-lease van 26 november. De figuur van 5 november toont FUXA01 en PLC01 op hun NAT-adres van vóór de OT-migratie. De eenvoudige figuren van 20, 21 en 27 november en de figuur van 5 november tonen geen MAC-adressen; die staan in A1 en in de [componenttabel](#11-componenten-zones-en-officiële-aliassen).

De [publieke figuur van 5 november 2026](diagrammen/HT-NETWERKARCHITECTUUR-PUBLIC-2026-11-05.svg) dateert van vóór de OT-migratie en toont OpenPLC nog als gepland. De eerdere, niet-officiële aliasnamen zijn vervangen door de officiële.

De versies van 15 november, [diagram A](diagrammen/HT-ARCHITECTUUR-A-HUIDIG-PUBLIC-2026-11-15.svg) en [diagram B](diagrammen/HT-ARCHITECTUUR-B-DOELONTWERP-PUBLIC-2026-11-15.svg), blijven bewaard als gedateerde weergave van die stand. De versie van diagram A van 20 november ([overzicht](diagrammen/HT-ARCHITECTUUR-A-HUIDIG-PUBLIC-2026-11-20.svg), [A1](diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-11-20.svg), [A2](diagrammen/HT-ARCHITECTUUR-A2-BEHEER-EN-ZONEGRENZEN-PUBLIC-2026-11-20.svg), [A3](diagrammen/HT-ARCHITECTUUR-A3-TESTSTATUS-PUBLIC-2026-11-20.svg), [eenvoudig](diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-11-20.svg)) blijft eveneens als momentopname bewaard, net als de versie van 21 november ([overzicht](diagrammen/HT-ARCHITECTUUR-A-HUIDIG-PUBLIC-2026-11-21.svg), [A1](diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-11-21.svg), [A2](diagrammen/HT-ARCHITECTUUR-A2-BEHEER-EN-ZONEGRENZEN-PUBLIC-2026-11-21.svg), [A3](diagrammen/HT-ARCHITECTUUR-A3-TESTSTATUS-PUBLIC-2026-11-21.svg), [eenvoudig](diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-11-21.svg)). De versie van 27 november (A, A1–A3, eenvoudig) en [diagram B van 20 november](diagrammen/HT-ARCHITECTUUR-B-DOELONTWERP-PUBLIC-2026-11-20.svg) blijven als historische momentopnamen beschikbaar. Gebruik voor de actuele situatie diagram A en B van 9 december 2026.

## 6. Documentatie en governance

- [Architectuurbaseline / CAT/ACE v0.4](ARCHITECTUUR_BASELINE.md)
- [Netwerkontwerp en trust boundaries](NETWERKONTWERP.md)
- [pfSense-plan](PFSENSE_PLAN.md)
- [Linux/Cockpit](LINUX_COCKPIT_SERVICE.md)
- [Azure free-first doelontwerp](VOORBEELDMODEL-HYBRIDE-TOPOLOGIE-AZURE-GRATIS.md)
- [M02 Phoenix Recovery — Foundation V1.0](../Labs/M02-Phoenix-Recovery/README.md)
- [Historisch M02-ontwerp v0.5.1](../Governance/M02-Phoenix-Recovery/README.md)

**Publicatiegrens:** deze figuren en tabellen zijn gesaneerd; een volledige review van repo-historie, issues en alle artifacts blijft een aparte controle. Zie het [publicatiebeleid](../Governance/PUBLICATIEBELEID.md).

## M04-netwerkdelta — 20 november

[AS-IS netwerkpaden](NETWERKONTWERP.md#m04-as-is--netwerkpaden-beoordeeld-op-20-november) · [pfSense-review](PFSENSE_PLAN.md#m04--configuratiereview-en-deeltests-op-20-november) · [Gescopeerde C2-testronde](../Projectlogboeken/2026-11-20-m04-core-c2-netwerkvalidatie.md). De netwerkdelta geeft de getoonde beheer-, LAB-, OT-, IPv6- en WAN-scope weer en is verwerkt in [diagram A van 20 november](diagrammen/HT-ARCHITECTUUR-A-HUIDIG-PUBLIC-2026-11-20.svg).


## Statusdelta 21 november 2026 — beheernetwerk en OT

Volgens de eigenaarsessie blokkeerde pfSense drie directe management→PLC-pogingen op TCP/502, TCP/22 en TCP/44818. Dit is **TESTED / scoped PASS voor de werkelijk gebruikte virtuele beheerbron**, niet de formele acceptatie van F13–F15 of AC04/AC07. De LAN-route is verwijderd. Formele bronacceptatie en tijdreview per poort staan open. **F24 · scoped PASS voor TCP/502 en TCP/8080.** pfSense ontving zes SYN-pakketten op de gesimuleerde WAN-grens, drie per doelpoort. De IPv4-default-deny blokkeerde ze alle zes. De gelijktijdige, op bron, doel en beide poorten gefilterde OT-capture bevat nul pakketten.

De historische afbeeldingen van 27 november tonen de **topologie en teststand van die datum** (AC05 P1–P4), inclusief de C3-resultaten uit het [gesaneerde sessielog van 21 november](../Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md). Voor de actuele stand gelden diagram A en B van 9 december 2026 hierboven. Geen directe permanente fysieke-host→OT-route of industriële DMZ in deze fase.

## AC05 P3/P4 · actuele tussenstand 27 november

**P3/P4 TESTED / scoped PASS:** één HMI-agent is op de Wazuh-manager geregistreerd en offline vanaf een read-only ISO geïnstalleerd. De pakketstatus is installed; de agentservice is inactive. Sleutelimport, actieve verbinding, eventingestie en FIM blijven **PENDING**. AC05 integraal **PENDING**. [Uitvoeringslog](../Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md). De eerdere nul-agentstand is historisch.

## Statusdelta 15–16 december 2026

De diagrammen houden hun peildatum van 9 december. Daarna is het volgende vastgelegd:

- PLC01 gebruikt net als FUXA01 de firewall (`10.84.70.1`, `PFSENSE_OT_IP`) als tijdbron. De gerichte blokkadeproeven F19–F21 zijn op 15 december herhaald en binnen sessiescope **TESTED / scoped PASS**; de historische registerverdicts (waaronder **DESIGN-CONFIRM** voor F20 en F21) blijven ongewijzigd.
- IPv6 is in het lab niet routeerbaar. De brede LAN IPv6-allow is uitgeschakeld (16 december). Handhaving is niet getest.
- De beheer-VM (`10.84.30.16/24`, `MGMT_NET_IP`) is geaccepteerd als representatieve bron voor F13–F15. De verdicts zijn niet gewijzigd.

AC04, AC05, AC07 en AC09 blijven **PENDING**. [Log 15 december](../Projectlogboeken/2026-12-15-m04-ot-regressie.md) · [Log 16 december](../Projectlogboeken/2026-12-16-m04-ipv6-bron-en-beheer.md)
