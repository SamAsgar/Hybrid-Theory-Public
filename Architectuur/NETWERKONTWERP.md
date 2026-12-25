# Netwerkontwerp en beveiligingsgrenzen | Hybrid-Theory

**Bijgewerkt:** 25 december 2026 (adresweergave en actualisatie 15–16 december); tabellen en diagrammen stand 9 december 2026 · **Classificatie:** gesaneerde architectuurpublicatie · **Bronnen:** [publieke mastertestmatrix](../Labs/MASTER-TEST-MATRIX.csv), gedateerde sessielogs en HT-C-010.

Dit document heeft twee lagen die niet door elkaar mogen lopen: de **geobserveerde situatie** (§1) en de **doelarchitectuur HT-C-010** (§2–§3). Adressen staan als synthetisch adres met de officiële alias erbij: intern uit `10.84.0.0/16`, internetadressen uit `203.0.113.0/24`; de [componenttabel](README.md#11-componenten-zones-en-officiële-aliassen) en het [synthetische adresplan](README.md#12-synthetisch-adresplan-sna) staan in Architecture.

## 1. Geobserveerde infrastructuur (afgebakend bewijs)

| Onderdeel | Technologie | Status en bewijsgrens |
|---|---|---|
| LAB | VMware LAN Segment, pfSense/Kea DHCP (`10.84.40.1`, `PFSENSE_LAB_GW_IP`) | **IMPLEMENTED**; gerichte netwerk-/DHCP-/firewalltests PASS |
| OT-zone | Eigen VMware LAN Segment, aparte pfSense-interface (`10.84.70.1/24`, `PFSENSE_OT_IP`) | **IMPLEMENTED** (8 nov.), zonder upstream-gateway. PLC01 staat sinds 8–9 nov. in dit segment en FUXA01 sinds 11–15 nov. Meerdere specifieke LAB→OT- en OT→LAB-/externe-bestemming-blokkeringen zijn op 19 nov. getest en met pfSense-logs gecorreleerd; het afgebakende beheerpad is positief getest. Integrale isolatie van de zone (AC04/AC07) **NIET BEWEZEN**. [Log 8 nov.](../Projectlogboeken/2026-11-08-m04-ot-firewallinterface.md) · [Log 9 nov.](../Projectlogboeken/2026-11-09-m04-plc-migratie-governance-publiek.md) · [Log 11 nov.](../Projectlogboeken/2026-11-11-m04-segmentatie-en-beheer-validatie.md) |
| Beheer (MGMT) | VMware host-only, Cockpit/pfSense GUI (`10.84.30.5`, `PFSENSE_MGMT_IP`) | Beheer binnen eerdere tests bereikbaar; actuele NIC-/routingstatus deels OPEN |
| Updates en WAN-simulatie (WAN-SIM) | VMware NAT (`10.84.20.141`, `PFSENSE_WAN_IP`) | Tijdelijk egresspad gebruikt; NAT is geen isolatiegarantie voor het thuisnetwerk |
| Windows/Identity | Windows Server en Windows 11 | AD DS/forest, DNS/SRV, domain join, testlogin en GPO **PASS binnen scope** |
| GNS3 | VPCS, switch, Wireshark | ARP/ICMP/capture **PASS** in een losstaande simulatie |
| FUXA01 en PLC01 | Ubuntu/Docker met FUXA (SCADA/HMI) en OpenPLC-runtime, beide in de OT-zone (`10.84.70.24/24`, `FUXA01_OT_IP`; `10.84.70.13/24`, `PLC01_OT_IP`) | Na correctie is OpenPLC bij een tweede PLC01-reboot automatisch opgestart; FUXA herverbond en START→STOP met PLC-readback is op 19 nov. **TESTED / scoped PASS**. Onafhankelijke evidence-review en formele AC01–AC03-acceptatie **PENDING**. *Historisch:* baseline AC01–AC03 **PASS binnen scope** op de eerdere NAT-topologie (6 nov.). [Log 15 nov.](../Projectlogboeken/2026-11-15-m04-ot-modbus-applicatievalidatie.md) |
| Wazuh | SIEM-manager/indexer/dashboard in het LAB (`10.84.40.26/24`, `WAZUH_CURRENT_IP`), met vaste adresreservering sinds 27 november | Start, dashboardlogin en P1–P4 gericht getest. In de P5-sessie was één HMI-agent geauthenticeerd verbonden. Registratie, rebootpersistentie en P6 blijven open |
| Recovery | M02 Phoenix Recovery | **PLANNED**. De geïsoleerde AC09-herstelproef is op 5 december aan M02 overgedragen en blijft **PENDING** |
| Azure · FORGE | Afzonderlijke cloud-GPU-bouwsteen (`10.84.160.11`, `FORGE_PRIVATE_IP`; `203.0.113.158`, `FORGE_PUBLIC_IP`) met lokaal gebonden desktopdienst en AI-runtime | Positieve SSH-sleutellogin en desktoplogin via SSH-tunnel **TESTED** binnen scope. Effectieve toegang, negatieve proeven en integrale bereikbaarheid naar de labzones staan open. [A4](diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.svg) |
| Azure · HT-C-010 | Arc/Entra/VNets | **PLANNED** |

Deze gegevens komen uit gedateerde sessielogs en zijn **geen nieuwe live-meting**. pfSense heeft vier interfaces: WAN, LAN/MGMT, LAB en OT. Werkelijke adressen en hun vertaling worden niet gepubliceerd; de getoonde adressen zijn synthetisch ([PUB-DEC-004](../Governance/BESLUITENLOG.md#pub-dec-004) en [PUB-DEC-005](../Governance/BESLUITENLOG.md#pub-dec-005)). De MAC- en IPv6-waarden per interface staan in de [componenttabel](README.md#11-componenten-zones-en-officiële-aliassen).

### 1.1 Huidige verkeersstromen (stand 9 december 2026)

![Diagram A2: beheerpaden en OT-zonegrens per verkeersstroom, stand 9 december 2026](diagrammen/HT-ARCHITECTUUR-A2-BEHEER-EN-ZONEGRENZEN-PUBLIC-2026-12-09.svg)

*Figuur A2. Architectuurillustratie, **geen testbewijs**. Topologie: [diagram A1](diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-12-09.svg) · statustabel en legenda: [diagram A3](diagrammen/HT-ARCHITECTUUR-A3-TESTSTATUS-PUBLIC-2026-12-09.svg).*

| # | Stroom | Pad | Status binnen de geteste scope |
|---|---|---|---|
| 1 | FUXA01 (`10.84.70.24/24`, `FUXA01_OT_IP`) → PLC01 (`10.84.70.13/24`, `PLC01_OT_IP`), Modbus TCP/502 | **Rechtstreeks binnen het OT-subnet**; niet via de pfSense-router | TCP-handshake (15 nov.) en na PLC01-reboot FUXA-herverbinding en HMI START→STOP met PLC-readback (19 nov.) **TESTED / scoped PASS**; formele evidence-review **PENDING** |
| 2 | Beheerbron (`10.84.30.1`, `MGMT_CLIENT_IP`) → webbeheer van PLC01 (TCP/8080) en FUXA01 (TCP/1881) | MGMT → `10.84.30.5` (`PFSENSE_MGMT_IP`) → bronbeperkte LAN-forward → OT; alleen vanaf de aangewezen beheerbron | **TESTED** (11 en 15 nov.; TCP/8080 herbevestigd 20 nov.); authenticatie/TLS open |
| 2a | Ubuntu-beheer-VM (`10.84.30.16/24`, `MGMT_NET_IP`) → PLC01 direct, TCP/502, 22 en 44818 (F13–F15) | Beheer-VM → pfSense LAN → beheer-naar-OT-regel; de fysieke labhost krijgt geen directe OT-route | Geblokkeerd: **TESTED / scoped PASS** vanaf de beheer-VM (21 nov.); formeel **PENDING** (log-/pcapcorrelatie). De eigenaar accepteerde deze bron op 16 december als representatief |
| 2b | Beheerbron → Wazuh-dashboard | Bronbeperkte LAN-forward naar het dashboard in LAB | Positieve dashboardforwardtest op 1 december volgens het sessielog. Bewijsreview en opname in de testmatrix staan open |
| 2c | Beheerbron → FUXA01-SSH | Tijdelijke bronbeperkte LAN-forward | **CONFIGURED** tot de M04-eindevaluatie. Een afzonderlijke publieke testregistratie voor deze forward ontbreekt |
| 3 | LAB → OT | Via pfSense | **Geblokkeerd binnen geteste scope**: gerichte TCP/502- en TCP/1881-denyflows (19 nov.) en LAB→PLC01 TCP/8080, 22, 44818 en ICMP (F09–F12, 20 nov.) met pfSense-BLOCK-logs, **TESTED / scoped PASS**; niet de gehele AC04/AC07-matrix |
| 4 | LAB → publiek IPv4 | LAB → pfSense → WAN (VMware NAT) | **PASS** binnen scope (26 okt.) |
| 5 | LAB → thuisrouter (ICMP) | LAB → pfSense | **Geblokkeerd**: **PASS** (26 okt.), alleen voor de geteste bestemming en dit protocol |
| 6 | OT → andere zones en internet | Via de pfSense-OT-interface | Gerichte OT→LAB ICMP en OT→extern ICMP/TCP 443 (19 nov.) en OT→beheerhost, pfSense-beheer, pfSense-SSH en externe HTTP (F16–F19, 20 nov.) zijn met pfSense-BLOCK-events gecorreleerd (**TESTED / scoped PASS**); alternatieve paden/protocollen en integrale AC04 **PENDING** |
| 6a | OT → externe DNS (UDP/53) en NTP (UDP/123) (F20/F21) | Via pfSense OT | Historische blokkades van 20 november. Registratiestatus **DESIGN-CONFIRM** |
| 6a.1 | PLC-resolverconfiguratie (F20-CFG) | PLC01 | **OBSERVED** zonder DNS-resolver. DNS-handhaving is in deze observatie niet getest |
| 6a.2 | HMI → NTP op pfSense OT (F21-POS) | FUXA01 → UDP/123 op de OT-interface | **TESTED / scoped PASS** voor één client en meetmoment. Op 15 december is ook PLC01 met dezelfde tijdbron gesynchroniseerd (scoped PASS). Beide passregels wachten op registratie in het firewallregister. [Gesaneerde F21-evidence](../Labs/M04-Network-Citadel/M04-Bewijsvoering/26_CORE_F21_time_sync/README.md) |
| 6b | IPv6 LAB/beheer → OT (F22/F23) | Historische route-inspectie | **NO-ROUTE-VERIFIED** binnen de bekeken topologie. De OT-observaties F22-OBS/F23-OBS melden alleen link-local en geen IPv6-default-route. Op 16 december is bevestigd dat IPv6 in het lab niet routeerbaar is en is de brede LAN IPv6-allow uitgeschakeld. IPv6-handhaving is niet getest |
| 6c | WAN → OT (F24) | Tijdelijke WAN-bron → pfSense WAN → PLC, TCP/502 en TCP/8080 | **Scoped PASS**. Zes SYN op WAN, zes gelogde blokkades en nul treffers op OT. |
| 7 | HMI-agent → Wazuh | HMI → pfSense OT → SIEM op IPv4 TCP/1514 | P2 scoped PASS voor TCP/1514 en de gerichte blokkades. P3/P4 registratie en installatie zijn getest. P5-connectiviteit is in de sessie gezien en [evidence](../Labs/M04-Network-Citadel/M04-Bewijsvoering/24_EXT_AC05_P5_agent_health/README.md) is geïmporteerd. P5-registratie, rebootpersistentie, P6 en integrale AC05-acceptatie blijven **PENDING** |
| 8 | GNS3-testnet ↔ overige netten | Losstaand GNS3-testnet | ARP/ICMP **PASS** binnen het testnet. Integrale isolatie blijft open |

Stroom 1 is **geen firewallregel**: verkeer tussen twee hosts in hetzelfde subnet passeert de firewall niet en zegt dus niets over de zonegrens. Het beheerpad gebruikt de aangewezen bron en de expliciet toegestane webservices. Zie de C2-update voor de actuele scope. **M04-CORE blijft IN PROGRESS.**

## 2. HT-C-010: doelarchitectuur en toekomstige netwerkgrenzen

![Diagram B: doelarchitectuur HT-C-010 met zes zones, twee Azure-subscriptions en M02 Phoenix Recovery](diagrammen/HT-ARCHITECTUUR-B-DOELONTWERP-PUBLIC-2026-12-09.svg)

*Figuur B. Ontwerpillustratie, **geen configuratiebewijs**. De bestaande netwerken WAN-SIM, MGMT, LAB en OT zijn **IMPLEMENTED** (figuur A). Van de zes HT-C-010-doelzones bestaat alleen OT al als eigen segment; IT-servers, IT-clients, Security, private services en GNS3 zijn als afzonderlijke zones **PLANNED**, net als Azure en M02.*

De doelarchitectuur scheidt IT-servers, clients, private services, Security/Wazuh, OT/FUXA/OpenPLC en GNS3. pfSense **default deny** met expliciet goedgekeurde diensten is de ontwerpregel, maar zulke zoneinterfaces en VLAN's zijn **niet automatisch gerealiseerd**: alleen de OT-interface bestaat.

| Van | Naar | Doeleis / status |
|---|---|---|
| IT | OT/PLC | Directe toegang blokkeren; gerichte LAB→OT-denies (19 nov.) getest, **nog niet als volledige zonegrens bewezen** |
| GNS3 | Andere zones | Geen route; afzonderlijk GNS3-bewijs bewijst dit niet zelfstandig |
| IT- en OT-agents | Wazuh | Alleen toegestaan agentverkeer; end-to-end ingestie nog te testen |
| FUXA01 | PLC01 | Strikt begrensde Modbus-communicatie (TCP/502) binnen de OT-zone; verkeer binnen hetzelfde segment loopt niet via de firewall. Deeltest **TESTED** (15 nov.) |
| IT-services | Azure | Alleen compatibele en toegestane uitgaande HTTPS-/proxyverbindingen |
| Labhost | Twee onafhankelijke providers (M02) | Versleutelde back-uproutes volgens [M02 Foundation V1.0](../Labs/M02-Phoenix-Recovery/README.md); de recovery-host in figuur B komt uit het historische ontwerp v0.5.1 |

## 3. Recovery en Azure

De actuele leidende M02-architectuur is [Foundation V1.0](../Labs/M02-Phoenix-Recovery/README.md): herstel van maximaal vier assets uit twee onafhankelijke, versleutelde providers (**PLANNED / NOT BASELINED**). Het [historische ontwerp v0.5.1](../Governance/M02-Phoenix-Recovery/README.md), zichtbaar in figuur B, plaatste een toekomstige recoveryhost **buiten de virtuele labzones** met een zelfstandig offsite-back-uppad. Geen restore-PASS of werkende immutable retentie wordt geclaimd.

De HT-C-010-baseline gebruikt **twee** voorgestelde subscriptions, elk met een eigen VNet: één voor management en één voor private-cloudoefeningen. Azure Arc vereist **op zichzelf geen VNet**. De twee voorgestelde HT-C-010-omgevingen blijven **PLANNED**. FORGE is de afzonderlijke bouwsteen uit A4. De documentatie vermeldt geen VPN, peering, Arc of hybride koppeling met het lab. Integrale bereikbaarheid is ongetest.

## 4. Openstaande punten en publicatiebeperkingen

- **TWIJFEL:** `LAB_NET_IP` (Ubuntu) en `DC01_LAB_IP` (Windows Server) zijn op verschillende meetdatums met dezelfde waarde vastgelegd (synthetisch `10.84.40.14/24`); gelijktijdig conflict niet aangetoond. De werkelijke waarde blijft privé.
- **TWIJFEL:** `GNS3_PC1_IP` in de zelfstandige GNS3-test heeft dezelfde waarde als `PFSENSE_LAB_GW_IP` (synthetisch `10.84.40.1`). De netwerken zijn gescheiden; een daadwerkelijke botsing is daarmee niet bewezen en ontstaat pas bij koppeling.
- **OPEN:** Wazuh-agentingestie, formele AC01–AC03-evidence-review, de overgedragen herstelproef, integrale OT-segmentatietests (AC04/AC07) en de effectieve Azure-toegang.
- **DOEL / GEEN AUTO-MIGRATIE:** nieuwe zones, routes, firewallregels of cloudresources vereisen expliciete scope, autorisatie, kostencontrole en relevante positieve/negatieve tests.

**Publicatie:** geen fysieke hostnamen, privérouteradressen, werkelijke IP-/MAC-adressen of private vertalingen; alleen geregistreerde synthetische adressen en de officiële aliasnamen. Deze gesaneerde illustraties zijn geen audit- of compliancebewijs. Zie [Architecture](README.md) en [publicatiebeleid](../Governance/PUBLICATIEBELEID.md).
## 5. M04-harmonisatie 19–20 november 2026

De op 19 november gedocumenteerde reboottest van PLC01 begon met **FAIL** (runtime aanwezig, motorprogramma gestopt). Na correctie van RUN-autostart volgden een geslaagde tweede reboot, FUXA-herverbinding en HMI START→STOP met PLC-statusreadback (**TESTED / scoped PASS**). Dit verandert de historische 15-november-baseline niet met terugwerkende kracht.

De nieuwe [M04-fase-20-galerij](../Labs/M04-Network-Citadel/M04-Bewijsvoering/20_OT_segmentation_and_regression/README.md) koppelt de deeltests aan gesaneerde screenshots. Specifieke LAB→OT, OT→LAB en OT→extern-negatieve flows zijn met BLOCK-logs verbonden. **Geen volledige AC04/AC07-acceptatie**: de resterende matrix vergt onder meer IPv6, UDP, beheer/NAT-scope, resterende WAN→OT-dekking, alternatieve routes en tijd-/regel-/pcapcorrelatie. [Publieke testmatrix](../Labs/MASTER-TEST-MATRIX.csv).

De private M04-testaanpak is op 20 november gerichter gemaakt om dubbele tests te vermijden, niet om controls over te slaan. pfSense-regelwijzigingen blijven onder autorisatie en herstelgates vallen; de getoonde back-upopties zijn **geen bewijs van een geslaagde config.xml-restore**. Diagram A (stand 20 november) en diagram B (ontwerp 5 november, statusnotities 20 november) zijn illustraties; er zijn geen nieuwe aparte zones of Azure-resources geïmplementeerd. De versies van 15 november blijven als historische weergave bewaard.

## M04 AS-IS | Netwerkpaden beoordeeld op 20 november

LAB en OT blijven afzonderlijke VMware LAN Segments. De aangewezen beheerbron `10.84.30.1` (`MGMT_CLIENT_IP`) bereikt via het host-only segment het firewallbeheer op `10.84.30.5` (`PFSENSE_MGMT_IP`). De firewall beperkt de beheertoegang tot de webservices OpenPLC TCP/8080 en FUXA TCP/1881 vanaf de aangewezen bron. TCP/8080 via de beheerforward is in deze sessie opnieuw aangetoond. De directe route van de beheerhost naar de PLC koos de fysieke uplink. Het directe beheerpad en de drie negatieve PLC-proeven blijven open.

De C2-sessie bevestigde gerichte LAB→PLC- en OT→beheer/firewall/extern-blokkades. Het IPv6-resultaat beschrijft de routes en L2-scope van de bekeken opstelling. Een brede LAN IPv6-allow blijft onder review. Aan het einde van de C2-sessie stond de live WAN-proef nog open. F24 heeft sinds 21 november een scoped PASS voor twee TCP-stromen. Wazuh OT-telemetrie, GNS3-schaaluitwerking en Suricata-alertcorrelatie horen bij EXT.

[C2-projectlog](../Projectlogboeken/2026-11-20-m04-core-c2-netwerkvalidatie.md) · [pfSense-controles](PFSENSE_PLAN.md#m04--configuratiereview-en-deeltests-op-20-november).


## Actualisatie 21 november 2026 — beheerzone/OT-ontwerp

In de bestaande topologie is vanuit een afzonderlijke virtuele managementbron driemaal een directe verbinding naar de PLC geprobeerd: Modbus TCP/502, SSH TCP/22 en EtherNet/IP TCP/44818. Volgens de eigenaarsessie blokkeerde pfSense deze drie verbindingen op de beheer-naar-OT-grens. **TESTED / scoped PASS voor de geteste managementbron.** De canonieke F13–F15-matrix noemt een andere bron; expliciete bronacceptatie, packetcapture-/log-review zijn nog **PENDING**. De tijdelijke LAN-route is verwijderd. Integrale AC04/AC07: **PENDING**.

De fysieke VMware-host krijgt geen permanente directe OT-route. Het beperkte webbeheer via de bestaande firewallportforwards blijft tijdelijk gehandhaafd. Uitbreiding van het virtuele beheerwerkstation en de industriële DMZ is uitgesteld tot na M04-CORE. De in het eerdere document opgenomen stand van 20 november blijft historische context.

**F24 · scoped PASS voor TCP/502 en TCP/8080.** pfSense ontving zes SYN-pakketten op de gesimuleerde WAN-grens, drie per doelpoort. De IPv4-default-deny blokkeerde ze alle zes. De gelijktijdige, op bron, doel en beide poorten gefilterde OT-capture bevat nul pakketten. De tijdelijke WAN-hostroute is verwijderd en Host-only-beheer is hersteld. De eindstand van de adapters moet nog worden vastgelegd. [Daglog](../Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md)

[Gesaneerd testlog 21 november](../Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md) · [M04 Issue #45](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/45).

**Onderbouwing stroom 7 (27 november).** Op 27 november is vanaf één OT-HMI naar één SIEM via IPv4/TCP getest. TCP/1514 maakte verbinding en leverde een PASS-log op. TCP/1515, TCP/443 en TCP/55000 gaven elk een timeout met bijpassende BLOCK-logs. **P2 TESTED / scoped PASS.** Op dat meetmoment stond de event- en FIM-validatie nog open. **AC05 PENDING.** [P2-uitvoeringslog](../Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md).

## AC05 P3/P4 · vervolg 27 november

**Historische sessiestand. P3/P4 TESTED / scoped PASS:** één HMI-agent is op de Wazuh-manager geregistreerd en offline vanaf een read-only ISO geïnstalleerd. De pakketstatus is installed; de agentservice is inactive. Sleutelimport, actieve verbinding, eventingestie en FIM blijven **PENDING**. AC05 integraal **PENDING**. Stroom 7 blijft de gerichte HMI→SIEM TCP/1514-verbinding. Geen nieuwe firewalluitzondering of openstelling van de enrollmentpoort. [Uitvoeringslog](../Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md).

## Actualisatie 15–16 december 2026

F19, F20 en F21 zijn op 15 december herhaald en opnieuw geblokkeerd (**TESTED / scoped PASS** binnen sessiescope; de historische registerverdicts, waaronder **DESIGN-CONFIRM** voor F20 en F21, blijven ongewijzigd). De brede LAN IPv6-allow die in de eerdere secties als open punt staat, is op 16 december uitgeschakeld en niet verwijderd. F22 en F23 zijn niet van toepassing als netwerkpad zolang er geen routeerbaar IPv6 is. Segmentatie binnen OT is nog niet beoordeeld. Integrale AC04/AC07: **PENDING**. [Log 15 december](../Projectlogboeken/2026-12-15-m04-ot-regressie.md) · [Log 16 december](../Projectlogboeken/2026-12-16-m04-ipv6-bron-en-beheer.md)
