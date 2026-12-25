# Engineeringroadmap | Hybrid-Theory

**Werkstatus per 02-11-2026, M04 bijgewerkt op 20-11-2026.** Fasen 0–7 zijn technische werkpakketten; **Lab 01 t/m Lab 05** zijn de beoordelings- en uitvoeringsdomeinen. Zij zijn niet één-op-één gelijk en hoeven niet numeriek te worden uitgevoerd. Zie [statuslegenda](../Governance/STATUSLEGENDA.md).

## Road to V1.0 (25 december 2026)

Het plan richting V1.0 staat in [Road to V1.0](../Onderzoek/Road-to-V1/README.md), met [de volledige PDF](../Onderzoek/Road-to-V1/HT-ROAD-TO-V1-PUBLIC.pdf), de missiematrix, de golven en de componentmatrix. De onderstaande tabellen blijven als eerdere stand bewaard.

## Missies M01–M11 · Foundation V1.0 (stand 3 december 2026)

Op 3 december 2026 heeft de Project Owner de missienummering formeel vastgesteld. Tien technische missies hebben elk één Foundation V1.0; M11 is de assurancemissie. Alle foundations staan in het Mission Progress Log op **PLANNED · NOT BASELINED**: de eigenaar stelt baseline b1 per missie afzonderlijk vast. Er worden geen voortgangspercentages gepubliceerd.

| Missie | Naam | Rol in de keten | Belangrijkste afhankelijkheden |
|---|---|---|---|
| [M01](../Labs/M01-Hypervisor-Fortress/README.md) | Hypervisor Fortress | Capaciteit, gastisolatie, hardening | Basis voor M04 en M06 |
| [M02](../Labs/M02-Phoenix-Recovery/README.md) | Phoenix Recovery | Onafhankelijk herstel uit twee cloudkopieën | Storage uit M07; herstelbewijs voor M03, M04, M10 |
| [M03](../Labs/M03-Identity-Dominion/README.md) | Identity Dominion | Domeinidentiteit, RBAC, identity-events | Bouwt op M01/M04; levert aan M08/M09 |
| [M04](../Labs/M04-Network-Citadel/README.md) | Network Citadel | IT/OT-segmentatie en OT-telemetrie | Gastisolatie uit M01; tijd/DNS voor M06/M10 |
| [M05](../Labs/M05-AI-Cadence/README.md) | AI Cadence | Begrensde AI-samenwerking, lokale loganalyse | Gesaneerde loginvoer |
| [M06](../Labs/M06-Adversarial-Ops/README.md) | Adversarial Ops | Defensieve validatie van detectie en triage | M01, M04-isolatie en AC05, herstelbare range |
| [M07](../Labs/M07-Cloud-Surface/README.md) | Cloud Surface | Beperkte hybride cloud binnen budget | Levert storage aan M02 |
| [M08](../Labs/M08-Socially-Awkward-Engineering/README.md) | Socially Awkward Engineering | Procedurele tabletop *False Authority* | Technisch autorisatiebewijs uit M03 |
| [M09](../Labs/M09-Process-Flows/README.md) | Process Flows | Leaver-keten tot intrekking van toegang | M03, M07, M08 |
| [M10](../Labs/M10-When-Shit-Hits-the-Fan/README.md) | When Shit Hits the Fan | Omkeerbare crisis als integratieproef | M02, identity, monitoring, M04-regressie |
| [M11](../Labs/M11-Compliance-Sentinel/README.md) | Compliance Sentinel | Assurance over M01–M10 | Bewijs van de technische missies |

**Historische mapping.** De onderstaande tabellen van november gebruiken de eerdere indeling M01–M05, waarin *M05* de assurancemissie Compliance Sentinel was. Die missie is nu **M11**; *M05* is nu AI Cadence. Historische ID's zoals M05-MINI-01 en M05-MS01 blijven ongewijzigd. [Mission Dashboard](../Labs/README.md) · [Mastertestmatrix](../Labs/MASTER-TEST-MATRIX.csv)

## Technische werkpakketten (historische stand)

| Fase | Technisch werkpakket | Aangetoonde status | Nog uit te voeren |
|---|---|---|---|
| **0** | Documentatie en portfolio-export | GitHub-zichtbaarheid **PUBLIC** (gecontroleerd 05-11-2026), publicatiegates **OPEN** | Secrets/history-scan, pixelredactie, ontbrekende bestanden, eigenaar-PASS voor gates |
| **1** | Ubuntu en Cockpit | **IMPLEMENTED**, gerichte beheerproeven **PASS** | Verder service- en herstelontwerp |
| **2** | pfSense en LAB-beveiliging | **IMPLEMENTED**; gerichte DHCP-/ICMP-/firewallproeven **PASS**, afzonderlijke OT-interface sinds 8 nov., PLC en HMI in die virtuele OT-zone bevestigd op 15 nov. | Integrale AC04/AC07-zone-/protocol- en egressvalidatie, beoordeling tijdelijke uitzonderingen |
| **3** | Windows Server 2025, AD/DNS, Windows 11 en GPO | **VERIFIED** voor gerichte AD/client-basistests op 1 november | Hardening, tijdbron, herstel, aanvullende negatieve tests |
| **4** | GNS3 en Wireshark | Kleine VPCS-/ARP-/ICMP-topologie **PASS** | Uitbreiding, tijdsynchronisatie, GNS3-dataplane-isolatie |
| **5** | Tweede fysieke Linux-host | **PLANNED** | Hardwareinstallatie, beheer, backup-/herstelontwerp |
| **6** | Azure / Azure Arc / Entra | **PLANNED** | Kosten, geschiktheid, toestemming en eventuele deployment |
| **7** | Backup en disaster recovery | **PLANNED** | Onafhankelijke off-host kopie en aantoonbare restore |

## Vijf canonieke labs (historische indeling tot 3 december 2026)

| ID | Labnaam | Werkstatus en begrenzing | Relevante rapportage |
|---|---|---|---|
| **M01** | **Lab 01 — Hypervisor Security & Virtualization Hardening** | **IN PROGRESS**; gerichte controlerondes PASS met één EXCEPTION; Milestone 01 niet behaald | [M01-deelreview](2026-11-01-hypervisor-fortress-deelreview.md) |
| **M02** | **Lab 02 — Backup, Recovery & Disaster Resilience** | **PENDING**; geen onafhankelijke off-host restore | [AD-herstelgrens](2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) |
| **M03** | **Lab 03 — Hybrid Identity & Access Management** | **IN PROGRESS**; AD-basis gescopeerd PASS; Entra/IAM-uitbreiding niet aangetoond | [AD/DNS/domain join/GPO](2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) |
| **M04** | **Lab 04 — Network Segmentation & Security Architecture** | **IN PROGRESS**. AC01–AC03-regressie na PLC-herstart **TESTED / PASS** binnen de geteste scope. AC04/AC07 gerichte netwerkdeeltests **PASS**. De integrale matrix en formele bewijsreview blijven **PENDING**. | [M04-basis](2026-11-06-m04-network-citadel-ot-baseline.md), [M04 11 nov.](2026-11-11-m04-segmentatie-en-beheer-validatie.md), [M04 15 nov.](2026-11-15-m04-ot-modbus-applicatievalidatie.md), [M04 19 nov.](2026-11-19-m04-openplc-autostart-en-ot-regressie.md), [M04 C2 20 nov.](2026-11-20-m04-core-c2-netwerkvalidatie.md) |
| **M05** | **Lab 05 — Regulatory Assessment & Security Assurance** | Tien chapters en zeven vaste methodiekvragen. Assessmentwerk **IN PROGRESS**, M05-MS01 **NOT ACHIEVED**; MINI-01 vijfdelige kennistraining afgerond, formele beoordeling PENDING. | [M05-documentatie en mini-index](../Labs/M11-Compliance-Sentinel/README.md#mini-exercise-index) · [CAT/ACE v0.4](../Governance/CAT_ACE_v0.4.md) |:projectlogboeken/ROADMAP.md

## Permanente Main Missions, milestones en mini-oefeningen

Sinds 20 november 2026 (besluit van Sam) zijn **M01–M05 permanente Main Missions**: ze krijgen geen definitieve afsluitstatus. Voortgang wordt gemeten via **milestones** met expliciete scope, vooraf vastgestelde acceptatiecriteria, bewijs, beoordeling en acceptatie door Sam. De bestaande fasen en labnamen behouden hun betekenis.

| Categorie | Identificatie | Levenscyclus | Afsluiting |
|---|---|---|---|
| **Roadmapfase** | 0–7 | Technisch werkpakket | Afgerond bij bewijs voor de faseacceptatie |
| **Foundation Lab** | Lab 01–05 | Naam van het onderzoeksdomein, gekoppeld aan M01–M05 | Volgt de missie |
| **Permanente Main Mission** | M01–M05 | Continu ontwikkelen, revalideren en verbeteren | **Nooit** definitief afgesloten |
| **Milestone** | `Mnn-MSnn` (bijv. M05-MS01) | Afgebakend doel met vooraf vastgestelde exitcriteria | **ACHIEVED** alleen na acceptatie door Sam |
| **Mini-oefening** | `Mnn-MINI-nn` (bijv. M05-MINI-01) | Klein werkpakket binnen een missie | Scoped verdict; sluit geen milestone of missie af |
| **Afgebakende zelfstandige missie** | Nog niet vastgesteld | Latere categorie ná M01–M05, met eigen begin- en eindcriteria | Eigen eindacceptatie |

**Stand 20 november 2026:** geen van M01–M05 heeft **Milestone 01** bereikt. Bestaande technische PASS-resultaten blijven scoped technische bevindingen; ze zijn geen milestone-afronding. Formuleringen als "geen integrale acceptatie" of "geen volledige missie-PASS" in gedateerde logs lezen als "geen milestone-acceptatie" ([Statuslegenda §3a](../Governance/STATUSLEGENDA.md#3a-missie--milestone--en-mini-oefeningstatus-20-11-2026)).

## Koppeltabel Fase ↔ Lab

Dit zijn **inhoudelijke raakvlakken**, geen afrondingscriteria en geen bewijs dat een lab door voltooiing van een fase automatisch PASS krijgt.

| Fase | Ondersteunt |
|---|---|
| **0** | Lab 01–05: governance, publicatie en evidence |
| **1** | Lab 01 (VM-/hostbasis), Lab 04 (beheergrenzen) |
| **2** | Lab 04 (firewall, segmentatie) |
| **3** | Lab 03 (AD, DNS en domeinclient) |
| **4** | Lab 04 (GNS3-netwerksimulaties) |
| **5** | Lab 02 (beoogde onafhankelijke herstelhost) |
| **6** | Lab 03 (beoogde Entra-integratie), Lab 04 (beoogde cloudnetwerkgrenzen) |
| **7** | Lab 02 (back-up en herstel) |

**Overkoepelend:** Lab 05 gebruikt geschikte controls en bewijs uit de andere labs; geen afzonderlijke technische fase impliceert daarmee een formele audit-PASS.

## Bewijs- en publicatiegrenzen

**Laatst gedocumenteerde pfSense-configuratie (1 november):** een tijdelijke IPv4 ALLOW Any-egressregel voor de Windows 11-testclient, onder de bestaande RFC1918-blockregel, was gebruikt voor gerichte internet-/activatietests. **Op 8 november stond deze regel nog in de regelset** (gelezen tijdens de M04-sessie, niet gewijzigd). De actuele toestand van deze regel is sindsdien niet opnieuw vastgesteld. Zie [sessielog](2026-11-01-windows-client-pfsense-windows-server-ad-ds.md) en [M04 OT-interface](2026-11-08-m04-ot-firewallinterface.md).

**GitHub-zichtbaarheid: PUBLIC** (gecontroleerd 05-11-2026); **publieke zichtbaarheid is geen publicatievrijgave.** Beeldredactie, volledige secretscan en Git-geschiedenis zijn niet volledig geverifieerd. Zie het [goedgekeurde publicatiebeleid](../Governance/PUBLICATIEBELEID.md).

**Redactie:** Opgesteld met ChatGPT op basis van metingen en besluiten van Sam; M04-regels op 08-11-2026 en 09-11-2026 bijgewerkt door Claude.

## M04 CORE C2 — 20 november 2026

[Projectlog](2026-11-20-m04-core-c2-netwerkvalidatie.md): gerichte extra LAB- en OT-denies bevestigd. De directe beheerroute, IPv6-beleidsreview, veilige WAN-test, DNS/NTP-ontwerp, herstelbewijs en formele acceptatie staan open. **AC04/AC07 integraal PENDING**. **AC05 PENDING**, **AC06/AC08 PLANNED**. De eigenaar bepaalt AC06-scope en cliëntaantal.


## M04-CORE update 21 november 2026

**M04-CORE IN PROGRESS · Milestone 01 open · AC04/AC07 integraal PENDING.** F24 is aangetoond voor TCP/502 en TCP/8080. F13–F15 wachten op formele bronacceptatie en review per poort. Beide tijdelijke routes zijn verwijderd. De adaptereindstand, DNS/NTP, IPv6 en alternatieve paden, AC01–AC03-review en herstelvalidatie staan open. EXT en de industriële DMZ volgen later. [Uitvoering en resterende stappen](2026-11-21-m04-core-management-segmentatie.md)

## M04-EXT AC05 · voortgang 27 november 2026

**P3/P4 TESTED / scoped PASS:** één HMI-agent is op de Wazuh-manager geregistreerd en offline vanaf een read-only ISO geïnstalleerd. De pakketstatus is installed; de agentservice is inactive. Sleutelimport, actieve verbinding, eventingestie en FIM blijven **PENDING**. AC05 integraal **PENDING**. P1/P2 eerder scoped PASS. [Gesaneerd log](2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md). CORE, AC06 en AC08 ongewijzigd.

## M04-EXT AC05 · voortgang 30 november–1 december 2026

**P5-A** configuratie en validatie scoped PASS. **P5-B t/m P5-E:** volgens het gedateerde log herstel van een sleutelmismatch, geauthenticeerde agentverbinding, resource- en functionele regressie scoped PASS; autostart **CONFIGURED**, persistentie na reboot niet bevestigd. De registratie van M04-AC05-P5 in de testmatrix staat nog op **PENDING** tot bewijsimport en review. **P6 (FIM van bron tot dashboard) en AC05 integraal PENDING.** [P5-A](2026-11-30-m04-ac05-p5a-preflight-agentconfiguratie.md) · [P5-B–E](2026-12-01-m04-ac05-p5-agentverbinding-en-gezondheid.md)

## M05 × M07 · voortgang 7–8 december 2026

Een aanvullende cloud-GPU-bouwsteen is ingericht. Beheerverbinding, GPU-detectie, een grafische sessie via een versleutelde tunnel, een lokale taalmodelruntime, twee tekstgeneratieproeven en volledige GPU-residentie van het geladen model zijn **TESTED (scoped PASS gerapporteerd)**. Herhaalbare benchmark, effectieve firewallregels, negatieve toegangsproef, kosten, teardown en hybride integratie blijven **PENDING**. Volgend werkpakket: containerplatform met grafische AI-interface. Dit is aanvullende ontwikkelactiviteit buiten de Foundation-doelversie; M05 en M07 Foundation V1.0 blijven **PLANNED · NOT BASELINED**, zonder AC-acceptatie of dubbele AC-telling. [7 december](2026-12-07-m05-m07-cloud-gpu.md) · [8 december](2026-12-08-m05-m07-ai-runtime.md)

## M05 × M07 · voortgang 10–13 december 2026

Naast de bouwsteen van 7–8 december is een tweede cloud-GPU-omgeving ingericht en opnieuw opgebouwd. Twee modellen zijn afzonderlijk getest, de grafische interface is via een beveiligd beheerpad bereikt en een deelherstel van applicatiegegevens is uitgevoerd. De eerste inhoudelijke proeven tonen fouten bij tijdsduur en eenheden. Vergelijkende evaluatie, beveiligingscontrole, volledig herstel en kosten blijven open. M05 en M07 Foundation V1.0 blijven **PLANNED · NOT BASELINED**. Logs: [10 december](2026-12-10-m05-m07-cloud-ai.md) · [11 december](2026-12-11-m05-m07-cloud-ai-webui.md) · [11 december, vervolg](2026-12-11-m05-m07-ai-framework.md) · [12 december](2026-12-12-m05-m07-ai-omgeving.md) · [13 december](2026-12-13-m05-m07-ai-evaluatie.md)

## M04 · voortgang 15–16 december 2026

De bedieningscyclus, de interne tijdbron voor PLC en HMI en de herhaalde blokkadeproeven F19–F21 zijn binnen sessiescope **TESTED / scoped PASS**; de historische registerverdicts (waaronder **DESIGN-CONFIRM** voor F20 en F21) blijven ongewijzigd. IPv6 is in het lab niet routeerbaar; de brede LAN IPv6-allow is uitgeschakeld. Handhaving van IPv6 is niet getest. **AC04, AC05, AC07 en AC09 PENDING.** [15 december](2026-12-15-m04-ot-regressie.md) · [16 december](2026-12-16-m04-ipv6-bron-en-beheer.md)
