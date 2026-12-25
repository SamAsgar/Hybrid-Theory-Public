# Hybrid-Theory

**Een zelfstandig gebouwd cybersecuritylab voor bedrijfs-IT en industriële besturing (OT).** In dit project onderzoek ik een praktische vraag. Hoe houd je een installatie bedienbaar en beperk je tegelijk welke systemen de besturing kunnen bereiken?

Op één fysieke host heb ik met VMware een bedrijfsnetwerk, een beheeromgeving en een gesimuleerde industriële installatie ingericht. Met Active Directory test ik hoe gebruikers toegang krijgen. Met de pfSense-firewall test ik welk verkeer tussen de netwerken is toegestaan. Per proef leg ik vast wat ik verwacht, wat ik waarneem en welke vragen openblijven.

## Het lab in beeld

[![Overzicht van de labhost, de pfSense-firewall, de beheer-, lab- en OT-netwerken, het afzonderlijke GNS3-testnet en de afzonderlijke FORGE-cloud](Architectuur/diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-12-09.svg)](Architectuur/diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-12-09.svg)

[Gedetailleerde topologie met netwerkzones](Architectuur/diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-12-09.svg) · [FORGE-cloud en AI-runtime](Architectuur/diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.svg) · [Architectuur en ontwerpkeuzes](Architectuur/README.md)

## Praktijkvoorbeeld · Network Citadel

Een bedieningsscherm (FUXA) stuurt een industriële controller (OpenPLC) aan die een motor simuleert. Nadat ik beide systemen naar het OT-netwerk had verplaatst, testte ik twee dingen die voor een bedrijf tegelijk moeten kloppen:

- **Kan de operator de installatie blijven bedienen?** Na een herstart gaf ik via het scherm een start- en stopcommando. In de controller las ik de bijbehorende statusverandering terug. [Bedieningstest van 19 november](Projectlogboeken/2026-11-19-m04-openplc-autostart-en-ot-regressie.md)
- **Houdt de firewall ongewenste toegang tegen?** pfSense blokkeerde vanaf de beheer-VM drie directe pogingen naar de controller. Vanaf een gesimuleerde WAN-bron bereikten zes SYN-pakketten de firewall op TCP/502 en TCP/8080. Alle zes werden geblokkeerd. De gelijktijdige gefilterde OT-capture bleef leeg. [LAN- en WAN-tests van 21 november](Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md)

## SIEM-koppeling vanuit OT: alleen wat nodig is

Na de vaste adresreservering voor de Wazuh-SIEM heb ik in pfSense één gerichte OT→SIEM-regel ingesteld voor agentcommunicatie op TCP/1514. De HMI kon deze verbinding opzetten; drie aanvullende verbindingen naar beheer- en registratiepoorten mislukten en zijn in pfSense als **BLOCK** teruggevonden. Dit is een **gescopeerde P2-PASS**, geen bewijs dat de SIEM al events verwerkt. De HMI-agent is handmatig geregistreerd en offline geïnstalleerd (**P3/P4 scoped PASS**). Volgens het log van 1 december is de agent na het herstellen van een sleutelmismatch geauthenticeerd verbonden; de gesaneerde selectie is op 8 december geïmporteerd. Op 15 december waren de SIEM-diensten en de HMI-agent actief ([gesaneerde beelden](Labs/M04-Network-Citadel/M04-Bewijsvoering/27_CORE_OT_regression/README.md)). De formele P5-registratie, rebootproef en integrale AC05-acceptatie staan open. De File Integrity Monitoring-test (P6) is volgens het privé bijgehouden sessielog op 1 december uitgevoerd; de bewijsreview staat open en de status blijft **PENDING**. [P5-log](Projectlogboeken/2026-12-01-m04-ac05-p5-agentverbinding-en-gezondheid.md). [P3/P4-uitvoeringslog](Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md). [Lees de gesaneerde P2-testregistratie](Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md).

## Identiteit en bedrijfscontinuïteit

**Hoe weet je of centraal beleid een werkplek bereikt?** Ik koppelde een Windows 11-werkplek aan een domein op Windows Server 2025 en meldde me aan met een testaccount. Een centraal ingestelde regel beperkte voor die gebruiker de toegang tot het Configuratiescherm. Zo kon ik op de werkplek zelf controleren of het beleid effect had. [Lees de identiteitsproef](Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md)

**Wat gebeurt er als de fysieke host uitvalt?** De virtuele systemen delen één machine. Daardoor kan één storing meerdere diensten tegelijk raken. Voor dat scenario werk ik aan een herstelontwerp waarin maximaal vier kritieke onderdelen terug te halen zijn uit twee onafhankelijke, versleutelde back-ups bij verschillende aanbieders. De volgende stap is een systeem daadwerkelijk terugzetten en meten hoe lang het duurt voordat de dienst weer bruikbaar is. [Bekijk het herstelontwerp](Labs/M02-Phoenix-Recovery/README.md)

## Missies

Elf missies bestrijken de onderliggende systemen, herstel, identiteit, netwerkbeveiliging, AI-samenwerking, defensieve validatie, cloud, de menselijke factor, processen, crisisbeheersing en de beoordeling van maatregelen. Elke technische missie heeft een Foundation V1.0 met acceptatiecriteria; alle staan op **PLANNED · NOT BASELINED**. Eerder werk behoudt zijn eigen, beperkte bewijsgrenzen. Stand: 17 december 2026.

| Missie | Stand |
|---|---|
| [M01 · Hypervisor Fortress](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/42) | Een deel van de controles op host en hypervisor is uitgevoerd. Voor klembord en slepen tussen host en gast geldt een uitzondering op geselecteerde Windows-VM’s. |
| [M02 · Phoenix Recovery](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/43) | Het herstelontwerp ligt er. Een restore op een afzonderlijke host moet nog worden aangetoond. |
| [M03 · Identity Dominion](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/44) | Active Directory, DNS, aanmelden op het domein en één groepsbeleid zijn getest. RBAC- en identity-eventtests volgen. |
| [M04 · Network Citadel](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/45) | PLC/HMI-bediening en gerichte firewallblokkeringen zijn getest (scoped PASS) en op 15 december opnieuw bevestigd, net als de interne tijdsynchronisatie. Op 16 december is de brede IPv6-toestemming op het beheernetwerk uitgeschakeld, omdat IPv6 in het lab nergens routeerbaar bleek. De diagrammen tonen de stand van 9 december. Logs: [15 december](Projectlogboeken/2026-12-15-m04-ot-regressie.md) en [16 december](Projectlogboeken/2026-12-16-m04-ipv6-bron-en-beheer.md). Voor de SIEM-koppeling zijn P1–P4 scoped PASS en was de agent op 15 december actief; de formele registratie staat open. FIM-detectie, herstel en integrale acceptatie volgen. |
| [M05 · AI Cadence](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/88) | Gepland: lokale, read-only loganalyse met een klein model op beperkte hardware. Op 7–8 december is een aanvullende cloud-AI-bouwsteen ingericht; een eerste tekstgeneratieproef is positief getest binnen de beschreven scope. Op 10–13 december is een tweede cloud-GPU-omgeving ingericht en opnieuw opgebouwd; in de eerste inhoudelijke proef waren zes van de tien antwoorden fout ([log 13 december](Projectlogboeken/2026-12-13-m05-m07-ai-evaluatie.md)). Herhaalbare prestatietests en formele acceptatie volgen. [Sessielog 7–8 december](Projectlogboeken/2026-12-08-m05-m07-ai-runtime.md) |
| [M06 · Adversarial Ops](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/89) | Gepland: één geautoriseerde, omkeerbare test van detectie en eerste triage. |
| [M07 · Cloud Surface](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/90) | Gepland: een kleine hybride cloud met vast budget. Een voorbeeldtopologie is uitgewerkt. Op 7–8 december is aanvullende cloudcompute met een versleutelde grafische beheerverbinding ingericht en positief getest. Toegangscontrole, kosten en opruimen staan nog open. [Sessielog](Projectlogboeken/2026-12-08-m05-m07-ai-runtime.md) |
| [M08 · Socially Awkward Engineering](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/91) | Gepland: een tabletop over misbruik van gezag, met fictieve rollen. |
| [M09 · Process Flows](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/92) | Gepland: een uitdienstproces tot en met het intrekken van alle toegang. |
| [M10 · When Shit Hits the Fan](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/93) | Gepland: één omkeerbare crisis als integratietest van detectie en herstel. |
| [M11 · Compliance Sentinel](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/46) | Beoordeelt het bewijs van de andere missies. Vier frameworkpilots op M04 staan op review open; de eerste casus (M05-MINI-01) is IN PROGRESS. [Educatief dossier](Labs/M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/README.md). |

### Road to V1.0: hoe de missies samenhangen

[![Missiematrix van elf bij elf met harde en zachte afhankelijkheden tussen de missies](Onderzoek/Road-to-V1/matrices/HT-ROAD-TO-V1-MISSIEMATRIX.svg)](Onderzoek/Road-to-V1/README.md)

Lees van links naar boven: de missie links levert iets dat de missie bovenaan nodig heeft. [Het plan met alle matrices](Onderzoek/Road-to-V1/README.md) · [Volledige PDF](Onderzoek/Road-to-V1/HT-ROAD-TO-V1-PUBLIC.pdf)

[Mission Dashboard](Labs/README.md) · [Mastertestmatrix](Labs/MASTER-TEST-MATRIX.csv) (56 acceptatiecriteria, waarvan 22 KO, en 52 technische testrecords) · [Roadmap](Projectlogboeken/ROADMAP.md)

## Technology Stack

| Technologie | Rol in het lab | Missies |
|---|---|---|
| VMware Workstation Pro | Hypervisor op één fysieke host; virtuele netwerken en snapshots | M01, M04 |
| pfSense | Firewall en router tussen beheer-, LAB-, OT- en WAN-zone; DHCP, NAT en logging | M04, M01 |
| Ubuntu Server en Cockpit | Linux-basis voor HMI, PLC en beheer | M04 |
| OpenPLC v3 | Gesimuleerde industriële controller (IEC 61131-3 Structured Text) | M04 |
| FUXA in Docker | HMI/SCADA-bedieningsscherm via Modbus TCP | M04 |
| Wazuh | SIEM en agent voor OT-telemetrie en File Integrity Monitoring | M04, M06 |
| Windows Server 2025 en Windows 11 | Active Directory, DNS, GPO en domeinwerkplek | M03, M08, M09 |
| GNS3 en Wireshark | Netwerksimulatie en packet captures | M04 |
| Microsoft Azure | Afzonderlijke FORGE-cloud-GPU-bouwsteen. Hybride integratie is gepland | M07, M02, M09 |
| Restic en object storage (gepland) | Versleutelde, onafhankelijke back-ups | M02 |
| Lokaal taalmodel | In FORGE op loopback beproefd. De lokale Foundation-proef voor read-only loganalyse blijft gepland | M05 |

## Competenties met bewijs

Alleen competenties met gepubliceerd bewijs staan hier; geplande onderwerpen staan bij de missies.

| Competentie | Bewijs | Bewijsgrens |
|---|---|---|
| Netwerksegmentatie en firewallbeleid | [M04-galerij](Labs/M04-Network-Citadel/M04-GALERIJ.md), [testmatrix](Labs/MASTER-TEST-MATRIX.csv) | Gerichte flows scoped PASS; integrale AC04/AC07 open |
| OT/ICS-basis (PLC, HMI, Modbus) | [OT-baseline](Projectlogboeken/2026-11-06-m04-network-citadel-ot-baseline.md), [regressie 19 november](Projectlogboeken/2026-11-19-m04-openplc-autostart-en-ot-regressie.md) | Functionele deeltests binnen scope |
| SIEM-integratie en troubleshooting | [Wazuh-deployment](Projectlogboeken/2026-11-04-wazuh-siem-deployment-en-herstel.md), [AC05-logs](Projectlogboeken/README.md) | Detectie van bron tot dashboard nog niet aangetoond |
| Identiteit en groepsbeleid | [AD/DNS/GPO](Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) | Basistests binnen scope |
| Hypervisorhardening | [M01-bewijsindex](Labs/M01-Hypervisor-Fortress/EVIDENCE-INDEX.md) | Deelcontroles; één EXCEPTION |
| Bewijsdiscipline en sanering | [Statuslegenda](Governance/STATUSLEGENDA.md), [saneringsrapport M04](Labs/M04-Network-Citadel/M04-SANITIZATION-REPORT.md) | Methodiek, geen externe audit |
| Control-assessment (ISO/IEC 27001) | [M05-MINI-01](Labs/M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/README.md) | Educatief; formele acceptatie PENDING |

## Bewijs en logboeken

Het [publieke Labs](Labs/README.md) koppelt tests aan gesaneerd bewijsmateriaal. De [M01-bewijsindex](Labs/M01-Hypervisor-Fortress/EVIDENCE-INDEX.md) registreert 82 screenshots, waarvan 46 gepubliceerd. De [M04-galerij](Labs/M04-Network-Citadel/M04-GALERIJ.md) bevat 367 gepubliceerde PNG's in 25 fasen; de vijf ontbrekende of gecureerde registraties blijven afzonderlijk zichtbaar in de index.

[Projectoverzicht 28–30 november](Projectlogboeken/2026-11-30-projectoverzicht-48uur.md) · [Alle projectlogboeken](Projectlogboeken/README.md) · [Roadmap](Projectlogboeken/ROADMAP.md) · [Statuslegenda](Governance/STATUSLEGENDA.md)


## About addresses and evidence (English)

**Synthetic infrastructure addresses.** The addresses in the architecture diagrams, address plans and firewall and traffic-flow tables are **synthetic documentation addresses**, shown next to the official alias. Internal IPv4 addresses come from `10.84.0.0/16`, internet addresses from `203.0.113.0/24` (RFC 5737) and MAC addresses from `00:00:5E:00:53:00` to `00:00:5E:00:53:FF` (RFC 9542). Observed IPv6 link-local addresses are derived from the synthetic MAC, or use a dedicated value from `fe80::84:0:53:0/112` without `ff:fe` when the real address is not MAC-derived. "Niet gemeten" (not measured) means that the real MAC was never recorded. They keep the prefixes, subnet relationships, gateways, DHCP, NAT and firewall relationships, ports and test outcomes of the lab. They are not the real lab addresses, and no lab system uses them. The real addresses and their mapping stay private.

This repository holds four kinds of material:

- **Sanitized evidence:** authentic screenshots from the real lab, marked *SANITIZED EVIDENCE*. Identifiers are irreversibly masked, replaced by official alias labels such as `PLC01_OT_IP`, or covered by neutral `REDACTED_*` masks. Screenshots never show synthetic addresses.
- **Context evidence:** reconstructed text renderings of private originals, marked *CONTEXT EVIDENCE*. This applies to the 51 published M04 phase-21 renderings. They are not authentic screenshots and only provide context for the test results recorded in the evidence descriptions.
- **Synthetic architecture representations:** diagrams and tables that describe the real lab with synthetic addresses. They are illustrations, not test evidence.
- **M05-MINI-01 case reports (PDF):** these reports combine three parts that must be read separately:
  - a **fictional business case** (a fictional distribution centre), whose scenario and impact are hypothetical;
  - **fictional example addressing**: marked RFC 5737 TEST-NET-1 addresses and locally administered MAC addresses. They are documentation examples, neither the real lab addresses nor the synthetic `10.84.0.0/16` addresses;
  - **real M04 test results** from this lab, assessed within their recorded test scope. No new live tests were performed for the reports.

## Portfolio

[Bekijk geselecteerde onderzoeksrapporten](Portfolio/README.md) · [Labs en technische bewijsvoering](Labs/README.md).

**Academisch fundament.** Mijn MSc-scriptie (Northumbria University, 2021) over systemisch risico en volatiliteitsspreiding is de inspiratiebron voor het onderzoek naar afhankelijkheden in dit lab. [Academische referenties](Onderzoek/Academische-Referenties/README.md).
