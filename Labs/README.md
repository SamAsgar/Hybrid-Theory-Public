# Labs | Mission Dashboard | Hybrid-Theory

Centrale navigatie voor de elf missies: status, acceptatiecriteria, tests, bewijs en mission issues. **Peildatum: 17 december 2026.**

Bewijsbestanden tonen uitsluitend de daarin beschreven observaties; ze bewijzen op zichzelf geen behaalde milestone of geaccepteerd criterium. Statusbron per missie is het privé bijgehouden Mission Progress Log; de getoonde stand is daar letterlijk van overgenomen. Er worden geen voortgangspercentages gepubliceerd: onbekend blijft onbekend.

## Mission Dashboard

| Missie | Issue | Foundation V1.0 | AC's (KO) | Tests | Eerder werk en bewijs (scoped, geen acceptatie) |
|---|---|---|---|---|---|
| [M01 · Hypervisor Fortress](M01-Hypervisor-Fortress/README.md) | [#42](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/42) | PLANNED · NOT BASELINED | 4 (2) | — | 46 gesaneerde screenshots (82 geregistreerd), [bewijsindex](M01-Hypervisor-Fortress/EVIDENCE-INDEX.md), [GAP-analyse](M01-Hypervisor-Fortress/GAP-ANALYSE.md) |
| [M02 · Phoenix Recovery](M02-Phoenix-Recovery/README.md) | [#43](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/43) | PLANNED · NOT BASELINED | 6 (3) | — | Foundation V1.0 (twee onafhankelijke providers); [historisch ontwerp v0.5.1](../Governance/M02-Phoenix-Recovery/README.md); geen restore aangetoond; herstelproef M04-AC09 op 5 december overgedragen (PENDING) |
| [M03 · Identity Dominion](M03-Identity-Dominion/README.md) | [#44](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/44) | PLANNED · NOT BASELINED | 6 (2) | — | [AD/DNS/domain join/GPO](../Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) binnen scope getest |
| [M04 · Network Citadel](M04-Network-Citadel/README.md) | [#45](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/45) | PLANNED · NOT BASELINED | 7 (3) | 44 | 367 gesaneerde PNG's in 25 fasen; OT-keten, gerichte segmentatie- en AC05 P1–P4-tests scoped PASS; positieve OT-tijdproef scoped PASS (5 dec.); P5-connectiviteit gemeld en bewijs geïmporteerd, review en registratie PENDING; P6 volgens sessielog uitgevoerd, review PENDING; OT-regressie op 15 december bevestigd; AC09 PENDING |
| [M05 · AI Cadence](M05-AI-Cadence/README.md) | [#88](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/88) | PLANNED · NOT BASELINED | 6 (3) | 4 | [AI-werkafspraken](../AI-Samenwerking/README.md); FORGE-bouwsteen met gescopeerde GPU- en runtimeproeven. GPU-residentie volgens het sessielog. Tweede cloud-AI-omgeving beproefd op [10–13 december](../Projectlogboeken/2026-12-13-m05-m07-ai-evaluatie.md). Benchmark en AC-acceptatie staan open |
| [M06 · Adversarial Ops](M06-Adversarial-Ops/README.md) | [#89](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/89) | PLANNED · NOT BASELINED | 7 (2) | — | Nog geen uitvoering |
| [M07 · Cloud Surface](M07-Cloud-Surface/README.md) | [#90](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/90) | PLANNED · NOT BASELINED | 6 (3) | 4 | [Voorbeeldtopologie](../Projectlogboeken/2026-10-31-voorbeeldtopologie-hybride-cloud.md); positieve beheerproeven op de afzonderlijke FORGE-cloud-VM (7–8 dec.). Effectieve toegang, kosten, teardown en HT-C-010-deployment staan open |
| [M08 · Socially Awkward Engineering](M08-Socially-Awkward-Engineering/README.md) | [#91](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/91) | PLANNED · NOT BASELINED | 6 (1) | — | Nog geen uitvoering |
| [M09 · Process Flows](M09-Process-Flows/README.md) | [#92](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/92) | PLANNED · NOT BASELINED | 3 (1) | — | Nog geen uitvoering |
| [M10 · When Shit Hits the Fan](M10-When-Shit-Hits-the-Fan/README.md) | [#93](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/93) | PLANNED · NOT BASELINED | 5 (2) | — | Nog geen uitvoering |
| [M11 · Compliance Sentinel](M11-Compliance-Sentinel/README.md) | [#46](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/46) | Assurancemissie | — | — | Vier frameworkpilots op M04: review open, hertest vereist; [M05-MINI-01](M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/README.md) IN PROGRESS |

**Totaal:** 56 acceptatiecriteria (22 KO) en 52 geregistreerde tests (M04 44, M05 4, M07 4) in één [mastertestmatrix](MASTER-TEST-MATRIX.csv). Geen criterium is formeel geaccepteerd; geen missie heeft een vastgestelde baseline of Milestone 01.

### Samenhang tussen de missies

[![Missiematrix van elf bij elf met harde en zachte afhankelijkheden tussen de missies](../Onderzoek/Road-to-V1/matrices/HT-ROAD-TO-V1-MISSIEMATRIX.svg)](../Onderzoek/Road-to-V1/README.md)

[Road to V1.0](../Onderzoek/Road-to-V1/README.md) bevat ook de planning in golven en de componentmatrix. Het is een plan en wijzigt geen enkele teststatus.

### Mastertestmatrix

[`MASTER-TEST-MATRIX.csv`](MASTER-TEST-MATRIX.csv) is de enige publieke testmatrix. GitHub toont haar als doorzoekbare tabel.

- **Record Type `TEST`:** een geregistreerde test met Test ID, verwacht en waargenomen resultaat, status en een publieke bewijsverwijzing waar die beschikbaar is. M04 heeft gerichte netwerk- en telemetrietests; M05 en M07 delen de FORGE-proeven, elk één keer geregistreerd onder één missie (geen dubbele telling) en zonder koppeling aan een criterium.
- **Record Type `AC`:** een acceptatiecriterium uit een foundation. Zonder test blijft *Test ID* leeg; er zijn geen test-ID's, resultaten of datums verzonnen. De notitie noemt de gekoppelde TEST-rijen.
- **Last Observed** is de datum van de laatste waarneming. **Last Verified** blijft leeg zolang er geen gereviewde run is; dat geldt nu voor alle rijen. Een historische PASS is geen actuele verificatie van een gewijzigde topologie.
- Statussen worden letterlijk overgenomen. Waar een gedateerd log verder is dan de registratie (M04-AC05-P5), staat dat in de notitie zonder statuspromotie. OBSERVED beschrijft een waargenomen configuratie of toestand. Handhaving vraagt een afzonderlijke proef.
- Paden in *Evidence Reference* zijn relatief aan de repositoryroot.

### Missienummering

De missienummering M01–M11 is op 3 december 2026 formeel vastgesteld. Tot die datum toonde Public de indeling M01–M05, waarin **M05 Compliance Sentinel** de assurancemissie was. Die missie is nu **M11** (map en issue [#46](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/46) hernoemd); **M05** is nu AI Cadence. De historische ID's M05-MINI-01 en M05-MS01 blijven behouden. De PDF's verwijzen rechtstreeks naar het [casusdossier onder M11](M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/README.md).

## Onderzoeksrapporten (PDF) / Research reports

Voor een compacte presentatie, zie [Portfolio](../Portfolio/README.md).

Gesaneerde rapporten voor stakeholders en IT-professionals. Netwerkadressen in deze rapporten zijn fictieve documentatievoorbeelden.

| Casus | Nederlands | English |
|---|---|---|
| **M05-MINI-01 — IT/OT-netwerksegmentatie en risicobeheersing** | [Lees rapport (PDF)](M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/M05-MINI-01-Educatief-Afsluitdossier.pdf) | [Read report (PDF)](M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/M05-MINI-01-IT-OT-Network-Segmentation-EN.pdf) |

De rapporten beschrijven een fictieve bedrijfscasus, controlinterpretatie (ISO/IEC 27001:2022), technische bewijsgrenzen en managementaanbevelingen. Het formele assessment en de eigenaarreview blijven PENDING; de rapporten vormen geen onafhankelijke audit of certificering. [Casusdossier](M11-Compliance-Sentinel/Assessment-Labs/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/README.md).

## Componentdocumentatie

Herbruikbare VMware- en platforminventarissen staan apart van de missie-indexen:

- [VMware-bewijsindex en inventaris](VMware/README.md)
- [Windows 11 Client](VMware/Windows%2011%20Client/README.md)
- [Windows Server 2025](VMware/Windows%20Server%202025/README.md)
- [pfSense](VMware/pfSense/)
- [Ubuntu / Cockpit](VMware/Linux/)
- [GNS3 / Wireshark](VMware/GNS3/)
- [FUXA](VMware/FUXA/)
- [OpenPLC Runtime](VMware/OpenPLC/)

Oudere componentbeelden hebben eigen bewijsgrenzen en mogelijk nog openstaande privacy-/publicatiereview; raadpleeg de bijbehorende documentatie. Zie ook het [AD-baselinerapport](../Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md).

## Status en bewijsgrenzen

De [statuslegenda](../Governance/STATUSLEGENDA.md) is leidend:

- **IMPLEMENTED:** component of instelling ingericht; geen automatisch bewijs van werking.
- **TESTED:** een specifieke test is uitgevoerd binnen de gerapporteerde scope.
- **VERIFIED:** een componentfunctie is met bewijs binnen een vastgelegde scope gecontroleerd.
- **PASS:** acceptatiecriteria gehaald binnen de expliciete testscope.
- **EXCEPTION:** bewust geaccepteerd restrisico, geen automatische PASS.
- **PENDING:** uitvoering, besluit of meting staat nog open.

Een configuratiebeeld kan inrichting aantonen, maar geen end-to-end werking. Lees per bewijsindex ook de beperkingen, gaps en saneringsrapporten. Originele screenshots en de koppeling tussen netwerkaliassen en werkelijke waarden blijven buiten deze publieke repository.
