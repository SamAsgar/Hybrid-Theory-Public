# Publiek besluitenoverzicht | Hybrid-Theory

**Type:** gesaneerde, afgeleide samenvatting. Historische beslissingen blijven onderscheidbaar van later uitgevoerde tests. Er worden geen private issues, individuele commentaren of persoons- en netwerkdetails gepubliceerd.

| ID | Datum | Onderwerp | Uitgangspunt / status |
|---|---|---|---|
| HT-001 | 25-10-2026 | Publiek technisch portfolio | Afzonderlijke gesaneerde publicatie-export, na expliciet vrijgavebesluit |
| HT-002 | 25-10-2026 | Reproduceerbare engineering | Technische testresultaten moeten per scope herleidbaar zijn |
| HT-003 | 25-10-2026 | Automation / Compliance / Efficiency | **HISTORISCH** onderzoeksperspectief; inmiddels opgevolgd door CAT/ACE v0.4, geen gecertificeerde methodiek |
| HT-004 | 25-10-2026 | Netwerkgrenzen | LAB, beheer en tijdelijke verbindingen gescheiden beoordelen |
| HT-005 | 25-10-2026 | pfSense WAN/LAB | Virtuele firewall met gerichte netwerkvalidatie, volledige isolatie blijft te testen |
| HT-006 | 25-10-2026 | Tweede fysieke Linux-host | **PLANNED**, geen restore-PASS |
| HT-007 | 25-10-2026 | Evidence-publicatie | Alleen gesaneerde, gecontroleerde bewijsstukken |
| HT-008 | 29-10-2026 | Governanceharmonisatie | Documentatie wijzigen betekent niet automatisch live systeemwijziging |
| HT-009 | 29-10-2026 | Technische engineeringworkflow | **Risk-Based Validation** blijft een operationele engineeringwerkafspraak: risicogestuurd, scopegebonden testen en geldig bewijs hergebruiken; geen gecertificeerde auditmethode |
| HT-010 | 31-10-2026 | Scheiding uitvoering en conceptonderzoek | Concepten vragen expliciete beslissing voordat ze in uitvoering worden genomen |
| HT-011 | 01-11-2026 | Flexible Security / Mission-Based Hardening | Operationele afspraak: risicogestuurd bouwen, bestaande geldige tests hergebruiken |
| HT-012 | 03-11-2026 | CAT/ACE v0.4 — onderzoeksdocumentatie | Actuele gepubliceerde onderzoeksvariant: **Audit / Cost / Efficiency**, inzetbaar intern, extern of hybride. Controlbewijs, kosteneffecten, veilige optimalisatie en Revalidation. **CONCEPT / NOT VALIDATED**; geen automatische uitvoering of attestatie |

## PUB-DEC-001 | 20-11-2026 | Permanent missionmodel en M05-structuur

**Besluit van Sam (20-11-2026), hier gesaneerd weergegeven:**

1. M01–M05 zijn **permanente Main Missions** zonder definitieve afsluitstatus; ontwikkeling en verbetering zijn continu.
2. Voortgang loopt via **milestones** met expliciete scope, vooraf vastgestelde acceptatiecriteria, bewijs, beoordeling en acceptatie door Sam. **Geen missie heeft Milestone 01 bereikt.** Technische PASS-resultaten blijven scoped bevindingen.
3. **Mini-oefeningen** sluiten geen milestone of missie af. **Afgebakende zelfstandige missies** vormen later een aparte categorie, met nog vast te stellen identificatie.
4. **M05 Compliance Sentinel** krijgt zeven onderzoekshoofdstukken (05.1–05.7) en één Framework Register ([M05-documentatie](../Labs/M11-Compliance-Sentinel/README.md)). ISO/IEC 27001:2022 Annex A is het primaire startkader voor M05-MINI-01; CAT/ACE v0.4 blijft experimenteel (**CONCEPT / NOT VALIDATED**).

**Status:** M05-uitvoering **PENDING**; M05-MS01 **NOT ACHIEVED** (exitcriteria **DRAFT**); M05-MINI-01 **PLANNED**; compliance- of assuranceverklaring **NOT ESTABLISHED**. Dit besluit autoriseert geen technische tests, configuratiewijzigingen of milestone-acceptatie.

**Publieke besluitreeks (besluit van Sam, 20-11-2026):** nieuwe publieke besluiten krijgen een eigen reeks `PUB-DEC-001`, `PUB-DEC-002`, enzovoort. De historische besluiten HT-001 t/m HT-012 hierboven blijven ongewijzigd en worden niet hernummerd of hergebruikt. De HT-reeks wordt voor nieuwe publieke besluiten niet voortgezet.

## Latere technische observaties

- Windows 11 OS, Lab-netwerk en VMware Tools zijn gerealiseerd.
- Windows Server 2025 is tot AD-domain controller gepromoveerd. DNS, domain join en één gebruikers-GPO werken binnen de aangetoonde testscope.
- De voorgestelde pre-promotiesnapshot is **niet** genomen. Een latere snapshot bestaat; herstel is **niet** getest.
- M01 — Lab 01 (Hypervisor Security & Virtualization Hardening) is gestart en heeft deelcontrols PASS met één EXCEPTION; geen mission-wide completion.
- De fysieke backuphost, Azure Arc en off-host disaster recovery zijn niet aangetoond.

## Scopeafspraken

Het historische experiment naar verkeer over een grens buiten het eigen lab wordt alleen op hoofdlijnen beschreven. Er zijn geen provideridentiteiten, handelingen aan externe netwerkapparaten of private adresgegevens gepubliceerd. Deze observatie verleent geen nieuwe toestemming.

**CAT/ACE v0.4:** [actuele documentatie](CAT_ACE_v0.4.md), `CONCEPT / NOT VALIDATED`. **CAT-C** bepaalt eisen; **ACE-Audit** toetst controles, **ACE-Cost** onderzoekt uitgaven en **ACE-Efficiency** onderbouwt veilige verbeteringen; wijzigingen worden opnieuw beoordeeld. Intern/extern/hybride zijn opties; publicatie of inhoudelijke review is geen implementatiegoedkeuring. De [v0.2-tekst](CAT_ACE_v0.2.md) blijft uitsluitend als historisch onderzoeksdocument bewaard.

**Publicatiestatus:** **GitHub-zichtbaarheid: PUBLIC** (gecontroleerd 05-11-2026). De HT-001/HT-007-publicatiegates zijn nog niet aantoonbaar afgerond. Zie [goedgekeurd publicatiebeleid](PUBLICATIEBELEID.md); dit is **geen EXCEPTION**.

**Statusgebruik:** [STATUSLEGENDA](STATUSLEGENDA.md).

**Redactie:** Opgesteld met ChatGPT op basis van metingen en besluiten van Sam.

<a name="pub-dec-002"></a>

## PUB-DEC-002 | 21-11-2026 | M05 chapterstructuur en mini-index
     
**OWNER APPROVED · Sam, 21 november 2026.** ID en tekst ter bevestiging bij merge. De vijf historische assessmentdossiers zijn opgenomen in tien inhoudelijke chapters. De zeven permanente onderzoekshoofdstukken 05.1–05.7 vormen de vaste methodiek. De [mini-index](../Labs/M11-Compliance-Sentinel/README.md#mini-exercise-index) registreert zeventien geplande oefeningen, elk in één chapter. Sam is owner. Een oefenmap ontstaat bij de start. Het [Framework Register](../Labs/M11-Compliance-Sentinel/README.md#6-framework-register) beheert de kaderkeuze.

M05-uitvoering **PENDING**, MS01 **NOT ACHIEVED**, exitcriteria **DRAFT**, CAT/ACE **CONCEPT / NOT VALIDATED**. C10 blijft intern en experimenteel. Publicatie volgt [PUBLICATIEBELEID §5a](PUBLICATIEBELEID.md#publicatiegates). Het restrisico rond publicatie blijft **OPEN**. Sam beslist afzonderlijk over de definitieve release.

<a name="pub-dec-003"></a>

## PUB-DEC-003 | 03-12-2026 | Missienummering M01–M11, Mission Dashboard en master testmatrix

**Besluit van Sam (03-12-2026), hier gesaneerd weergegeven:**

1. De actuele missienamen en nummering M01–M11 zijn leidend. Het assurancedomein heet voortaan **M11 Compliance Sentinel** (voorheen M05). De nieuwe M05 is **AI Cadence**; M06–M10 zijn Adversarial Ops, Cloud Surface, Socially Awkward Engineering, Process Flows en When Shit Hits the Fan.
2. Historische ID's blijven ongewijzigd, zoals `M05-MINI-01`, `M05-MS01` en de hoofdstuknummers 05.1–05.7. Historische PDF's worden niet aangepast. Aanvullend eigenaarbesluit: uitsluitend de hyperlinks naar het casusdossier worden bijgewerkt naar M11.
3. Eén publieke [master testmatrix](../Labs/MASTER-TEST-MATRIX.csv) vervangt de eerdere M04-deelmatrix en maakt expliciet onderscheid tussen acceptatiecriteria (`AC`) en tests (`TEST`).
4. M05–M10 worden gepubliceerd op basis van hun Foundation V1.0 met de werkelijke status **PLANNED · NOT BASELINED**.
5. De bestaande mapstructuur blijft behouden; aanvullende inhoud is in bestaande documenten opgenomen. Het [Mission Dashboard](../Labs/README.md) is het centrale overzicht.

**Status:** dit besluit wijzigt geen testverdicts en promoveert geen status. Geen missie heeft een baseline of milestone bereikt. Een onafhankelijke review is niet uitgevoerd.

<a name="pub-dec-004"></a>

## PUB-DEC-004 | 03-12-2026 | Synthetische adressering, selectieve gesaneerde bewijsbeelden en onafhankelijke audit op eigenaarbevel (OCAP)

**Besluit van Sam (03-12-2026), hier gesaneerd weergegeven:**

1. **Synthetische adressering (SNA).** `10.84.0.0/16` is het enige synthetische IPv4-blok voor afgeleide labdocumentatie. De mapping per asset en interface blijft uitsluitend privaat. De live configuratie wijzigt niet.
2. **Bewijsbeelden.** De eerdere screenshotvrije richting is vervangen door selectieve publicatie van gesaneerde afgeleide kopieën met technische meerwaarde, conform het [publicatiebeleid](PUBLICATIEBELEID.md). Originelen blijven privaat; de Git-geschiedenis wordt niet herschreven. Bewijsbeelden blijven als categorie **LOCKED** tot een afzonderlijk eigenaarbesluit.
3. **Twee repositories.** De private en de publieke repository blijven beide bestaan; er volgt geen rebuild, verwijdering of nieuwe repository.
4. **OCAP — onafhankelijke audit op eigenaarbevel.** Een onafhankelijke audit vindt uitsluitend plaats op expliciet bevel van Sam, door een ander AI-systeem dan de uitvoerder. De auditor adviseert **PASS**, **CONDITIONAL PASS** of **FAIL** en wijzigt, commit of merget niets zonder afzonderlijke opdracht. Sam beslist over acceptatie en merge. Er zijn geen autonome reviewrondes of procedurele stop-gates.

**Status:** dit besluit is geen publicatieautorisatie en wijzigt geen testverdicts, acceptatiecriteria, live configuratie of repository-instellingen. Eerdere publicatiebesluiten en het open restrisico rond historische publicaties blijven ongewijzigd.

<a name="pub-dec-005"></a>

## PUB-DEC-005 | 25-12-2026 | Synthetische MAC- en IPv6-adressen en internetadressen

**Besluit van Sam (25-12-2026), hier gesaneerd weergegeven.** Dit breidt [PUB-DEC-004](#pub-dec-004) punt 1 uit.

1. **MAC.** Synthetische MAC-adressen komen uit `00:00:5E:00:53:00` t/m `00:00:5E:00:53:FF` (documentatiereeks, RFC 9542). De alias blijft de naam.
2. **MAC niet gemeten.** Elke interface in een topologie krijgt een eigen synthetische MAC. Is de echte MAC niet vastgelegd, dan staat er "niet gemeten" bij. De echte MAC wordt nergens uit afgeleid.
3. **IPv6 link-local.** Alleen voor waargenomen adressen. De synthetische waarde is de EUI-64-vorm van de synthetische MAC van dezelfde interface. Een adres dat niet van een MAC is afgeleid, krijgt een eigen waarde zonder `ff:fe`.
4. **IPv4.** Interne adressen blijven in `10.84.0.0/16`. Internetadressen krijgen een waarde uit `203.0.113.0/24` (RFC 5737).
5. **Thuisnetwerk.** De labhost en de eigen thuisrouter krijgen een synthetisch adres zonder prefixlengte.
6. **Historische diagrammen.** De oudere diagramversies krijgen dezelfde adresweergave. Bestandsnaam, peildatum en teststatus blijven gelijk; er wordt niets verwijderd.
7. **Bewijsbeelden.** Schermafbeeldingen blijven gemaskeerd en ongewijzigd. Synthetische adressen horen er niet in.

**Status:** de vertaling naar werkelijke waarden blijft privaat. Dit besluit wijzigt geen testverdicts, acceptatiecriteria of live configuratie. Bewijsbeelden blijven als categorie **LOCKED**.

<a name="pub-dec-006"></a>

## PUB-DEC-006 | 25-12-2026 | Publieke editie van Road to V1.0

**Besluit van Sam (25-12-2026), hier gesaneerd weergegeven.** Het plan richting V1.0 wordt vóór de vrijgave van V1.0 gepubliceerd in een eigen, gesaneerde editie.

1. **Inhoud.** De [publieke editie](../Onderzoek/Road-to-V1/README.md) bevat de missies, chapters, criteria, matrices, geheugenprofielen en planning.
2. **Weggelaten.** Interne besluitnotities, ticketnummers, persoonlijke kosten, accountgegevens, details over noodtoegang en actuele open bevindingen.
3. **Status.** Het plan bewijst geen uitgevoerde test. Testverdicts, acceptatiecriteria in de mastertestmatrix en missiestatussen veranderen niet.
