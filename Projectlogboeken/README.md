# Projectlogboeken | Hybrid-Theory

De oorspronkelijke logs vormen **historische momentopnamen of later afgeleide rapporten**. Nieuwere, afzonderlijk gedateerde onderzoeksnotities overschrijven de oorspronkelijke testuitslagen niet. Voor actuele interpretatie: [roadmap](ROADMAP.md) en [statuslegenda](../Governance/STATUSLEGENDA.md).

| Datum | Verslag | Reikwijdte |
|---|---|---|
| 25 oktober | [Ubuntu/Cockpit en eerste engineeringstatus](2026-10-25-projectstatus.md) | Gesaneerde historische momentopname |
| 26 oktober | [pfSense gerichte netwerkproeven](2026-10-26-projectstatus.md) | Historische afgeleide testnotitie; beperkte ICMP-blokkade |
| 27 oktober | [Hostcapaciteit en geheugendiagnose](2026-10-27-hostcapaciteit-geheugendiagnose.md) | Metingen en destijds voorgesteld RAM-budget |
| 28 oktober | [GNS3/KVM, VPCS en parkeerregister](2026-10-28-gns3-kvm-diagnose-parkeerregister.md) | Gesaneerde historische diagnose |
| 27–28 oktober | [Installatiemedia en Windows Server 2025-installatie](2026-10-28-installatiemedia-en-windows-server-installatie.md) | Nieuwe gesaneerde samenvatting; OS-installatie PASS binnen scope, AD/DNS toen PLANNED |
| 29–30 oktober | [Documentatiestructuur en GNS3-tijdsynchronisatie](2026-10-30-documentatie-en-gns3-tijdsynchronisatie.md) | Documentatie PASS; GNS3-tijdsynchronisatie PARKED |
| 30–31 oktober | [Voorbeeldtopologie en gratis Azure-basis](2026-10-31-voorbeeldtopologie-hybride-cloud.md) | Ontwerp; geen deployment |
| 31 oktober | [Windows 11-installatie](2026-10-31-windows11-client-installatie.md) | Installatie-PASS; later configuratiewerk afzonderlijk |
| 1 november, eerdere sessie | [Windows 11/pfSense/Windows Server](2026-11-01-windows-client-pfsense-windows-server-ad-ds.md) | Installatie en netwerkbaseline; AD-promotie op dit sessiemoment nog PENDING |
| 1 november, later | [AD DS, DNS, domain join en GPO](2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) | Afgebakende technische PASS na de eerdere sessie |
| 1 november | [M01 — Lab 01: Hypervisor Security & Virtualization Hardening](2026-11-01-hypervisor-fortress-deelreview.md) | Gerichte controlerondes, PASS met één EXCEPTION; lab IN PROGRESS |
| 2–3 november | [OT-uitbreiding: FUXA SCADA/HMI](2026-11-03-fuxa-ot-uitbreiding.md) | Installatie en webinterface PASS binnen scope; OT-isolatie en hardening PENDING |
| 3–4 november | [Wazuh SIEM: deployment en schijfherstel](2026-11-04-wazuh-siem-deployment-en-herstel.md) | Dashboard bereikbaar; troubleshooting en herstel; agents en detectie toen nog niet |
| 4 november | [Phoenix Recovery en private-cloudonderzoek](2026-11-04-onderzoeksdag-phoenix-recovery-private-cloud.md) | Alleen architectuur-, risico- en vergelijkingsonderzoek; **geen technische labuitvoering** |
| 5 november | [OT-uitbreiding: OpenPLC Runtime](2026-11-05-openplc-installatie.md) | Installatie en webinterface PASS binnen scope; autostart NOT VERIFIED |
| 6 november | [M04 functionele OT-baseline](2026-11-06-m04-network-citadel-ot-baseline.md) | Gescopeerde AC01–AC03 PASS; OT-segmentatie nog PENDING |
| 7 november | [M04-CORE pre-migratiecheckpoint](2026-11-07-m04-core-pre-migratie-checkpoint.md) | Snapshotvoorbereiding gemeld; geen nieuwe technische tests of security-PASS |
| 7–8 november | [M04: OT-interface op de firewall](2026-11-08-m04-ot-firewallinterface.md) | OT-interface IMPLEMENTED met default deny; HMI/PLC nog niet verplaatst, isolatietests PENDING |
| 8–9 november | [M04: PLC-migratie, troubleshooting en governance](2026-11-09-m04-plc-migratie-governance-publiek.md) | Gesanitiseerde voortgang: PLC-netwerkmigratie en gerichte tests, governance- en publicatieproces; HMI-migratie, AC04/AC07 PENDING |
| 11 november | [M04: segmentatie en beheer gevalideerd](2026-11-11-m04-segmentatie-en-beheer-validatie.md) | Nieuwe tussenstand: HMI op OT, beheerverbindingen en gerichte LAB→OT-blokkade TESTED PASS; troubleshooting en vervolgcriteria; AC04/AC07 volledig PENDING |
| 15 november | [M04: OT Modbus-applicatievalidatie](2026-11-15-m04-ot-modbus-applicatievalidatie.md) | PLC en HMI op hetzelfde geïsoleerde OT-netwerk; Modbus-verbinding op applicatieniveau hersteld; afgebakende deeltests TESTED; AC04/AC07 en evidence-review PENDING |
| 19 november | [M04: OpenPLC-autostart en OT-regressie](2026-11-19-m04-openplc-autostart-en-ot-regressie.md) | Gesaneerde labupdate over PLC-herstart en functionele regressie. AC04/AC07 integraal PENDING. |
| 20 november | [M04: CORE C2-netwerkvalidatie](2026-11-20-m04-core-c2-netwerkvalidatie.md) | Gerichte LAB- en OT-blokkades, routecontrole en open acceptatiegates |
| 21 november | [M04 · LAN- en WAN-blokkades naar OT](2026-11-21-m04-core-management-segmentatie.md) | F13–F15 scoped PASS voor de beheer-VM. F24 scoped PASS voor TCP/502 en TCP/8080. Beide testroutes verwijderd. |
| 24 november | [M05-MINI-01 · IT/OT-controlassessment en rapportage](2026-11-24-m05-mini-01-controlassessment.md) (missie M11, historisch ID) | Kennistraining afgerond; casusassessment, 05.6/05.7 en eigenaarreview PENDING; geen nieuwe technische tests |
| 26–27 november | [M04 · AC05 SIEM-gezondheid en vast SIEM-adres](2026-11-27-m04-ac05-wazuh-health-en-vast-adres.md) | Read-only gezondheid PASS als observatie; vast SIEM-adres TESTED / scoped PASS; firewallregel, agent en detectietest nog niet uitgevoerd; AC05 PENDING |
| 27 november, vervolg | [M04 · AC05 P2 — OT→SIEM-firewallvalidatie](2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md) | Specifieke agentpoort TCP/1514 PASS; drie negatieve poortproeven met OT-default-deny-BLOCK-logs gecorreleerd. **P2 TESTED / scoped PASS**, [P2-bewijsbeperkingen](2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md#aanvullende-bewijsbeperkingen-uit-het-p2-tekstarchief); agent en FIM nog PENDING; AC05 integraal PENDING. |
| 27 november, vervolg P3/P4 | [M04 · AC05 agentregistratie en offline installatie](2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md) | P3/P4 TESTED / scoped PASS; managerregistratie en offline installatie bevestigd; service inactive. Agentverbinding/FIM en integrale AC05 PENDING. |
| 28 november | [Architectuuronderzoek en foundation-roadmaps](2026-11-28-architectuur-en-foundation-roadmap.md) | Gesaneerd architectuuronderzoek en documentaire herstructurering; geen nieuwe technische acceptatie |
| 28–29 november | [M11 · continuous assurance op de M04-pilot](2026-11-29-m11-continuous-assurance.md) | Vier frameworkpilots gekoppeld; review open, hertest vereist; geen nieuwe technische tests |
| 28–30 november | [Architectuur, technische documentatie en assurance](2026-11-30-projectoverzicht-48uur.md) | Gesaneerd 48-uursvoortgangslog; documentaire migratie, assurance en onderhoud; technische gates blijven open |
| 30 november | [M04 · AC05 P5-A preflight en agentconfiguratie](2026-11-30-m04-ac05-p5a-preflight-agentconfiguratie.md) | Preflight en configuratie scoped PASS; geen activatie |
| 30 november–1 december | [M04 · AC05 P5: agentregistratie, agentverbinding en gezondheid](2026-12-01-m04-ac05-p5-agentverbinding-en-gezondheid.md) | Geauthenticeerde agentverbinding, resources en regressie scoped PASS volgens log; autostart CONFIGURED; registratie P5 in de matrix PENDING; P6 en AC05 PENDING |
| 4 december | [Governance en architectuurharmonisatie](2026-12-04-governance-en-architectuurharmonisatie.md) | Documentaire afstemming PUB-DEC-004 en M02 Foundation; geen nieuwe technische acceptatie |
| 5 december | [AC09-herstelproef naar Phoenix Recovery](2026-12-05-ac09-overdracht-phoenix-recovery.md) | M02 voert de geïsoleerde herstelproef uit. Terugkoppeling aan M04 staat open. |
| 5 december | [M11-documentatie en hersteloverdracht](2026-12-05-m11-inhoudsscheiding-en-ac09-overdracht.md) | Structurele harmonisatie en educatieve documentatie; hersteloverdracht aan M02; geen technische acceptatie. |
| 6 december | [M05/M07 · AI- en Azure-onderzoek](2026-12-06-m05-m07-ai-en-azure.md) | Onderzoek en voorbereidingswerk; deployment, quota en formele acceptatie open. |
| 7 december | [M05/M07 · Cloud-GPU-bouwsteen](2026-12-07-m05-m07-cloud-gpu.md) | Infrastructuur ingericht; beheerverbinding en GPU-detectie TESTED (scoped PASS gerapporteerd); driver, kosten en formele acceptatie open. |
| 8 december | [M05/M07 · Eerste AI-runtime](2026-12-08-m05-m07-ai-runtime.md) | GPU-driver, grafische beheerverbinding, eerste tekstgeneratie en GPU-residentie TESTED (scoped PASS gerapporteerd); benchmark, security, kosten en formele acceptatie open. |
| 10 december | [M05/M07 · Aanvullende cloud-AI-runtime](2026-12-10-m05-m07-cloud-ai.md) | Twee modellen en GPU-berekeningen scoped TESTED; grafische interface geïnstalleerd, herstel en formele acceptatie open. |
| 11 december | [M05/M07 · Grafische AI-omgeving](2026-12-11-m05-m07-cloud-ai-webui.md) | Beheerherstel en browsertoegang TESTED; modeltest, herstelautomatisering en formele acceptatie open. |
| 11 december, vervolg | [M05/M07 · Eerste onderzoeksproeven](2026-12-11-m05-m07-ai-framework.md) | Eerste spreadsheetproeven en optimalisatiekandidaat; live integratie en benchmark open. |
| 12 december | [M05/M07 · AI-omgeving uitgebreid](2026-12-12-m05-m07-ai-omgeving.md) | Hulpmiddelen en profielen geïmporteerd, eerste proeven gerapporteerd; beveiligingscontrole en volledig herstel open. |
| 13 december | [M05/M07 · Evaluatie van een aanvullend AI-lab](2026-12-13-m05-m07-ai-evaluatie.md) | Eerste rekenproeven en gedeeltelijk applicatieherstel. Eindbeoordeling open. |
| 15 december | [M04 · Bediening en netwerkgrenzen](2026-12-15-m04-ot-regressie.md) | Simulatie, interne tijdbron en drie gerichte controles. Acceptatie blijft open. |
| 16 december | [M04 · IPv6 en beheerbesluiten](2026-12-16-m04-ipv6-bron-en-beheer.md) | IPv6 niet in gebruik, brede regel uitgeschakeld. Acceptatie blijft open. |

**Actueel overzicht:** [roadmap en missies M01–M11](ROADMAP.md) · [Mission Dashboard](../Labs/README.md) · [mastertestmatrix](../Labs/MASTER-TEST-MATRIX.csv). De volledige oorspronkelijke engineeringdiscussie is niet overgenomen; dit overzicht bevat uitsluitend bestaande bestanden.

**Redactie:** Opgesteld met ChatGPT op basis van metingen en besluiten van Sam; op 08-11-2026 en 27-11-2026 aangevuld door Claude; op 03-12-2026 aangevuld door Claude Code (Operation Public Mirror: negen nieuwe gesaneerde samenvattingen).
