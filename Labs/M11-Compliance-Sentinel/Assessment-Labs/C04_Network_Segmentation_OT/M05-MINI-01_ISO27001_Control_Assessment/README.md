# M05-MINI-01 · ISO 27001 Control Assessment — M04 Network Segmentation

**C04 · IN PROGRESS · 90 minuten (planning, niet gemeten)**

**Leerdoel.** Je beoordeelt één beheersmaatregel, netwerksegmentatie tussen IT en OT, zoals een auditor dat zou doen. Je vertaalt de control naar een toetsbaar criterium en scheidt ontwerp, implementatie en werking. Je conclusie reikt niet verder dan het bewijs: welke route, vanaf welke bron, in welke periode.

| Minuten | Wat je doet | Wat je oplevert |
|---|---|---|
| 0–15 | Teken de vertrouwensgrens tussen de zones en de OT-omgeving. Benoem wat beschermd wordt, welke dreiging speelt en wie het risico draagt. | Scope en één risicorecord |
| 15–35 | Bepaal per control (A.8.20 netwerkbeveiliging, A.8.21 netwerkdiensten, A.8.22 zonescheiding) of hij van toepassing is en waaraan je hem toetst. | Drie controlregels met normeditie en interpretatiegrens |
| 35–60 | Leg ontwerp, configuratie en testresultaten naast elkaar. Ga per geteste stroom na welke bron, welk tijdvenster en welk log- of capturebewijs het oordeel draagt. | Gescheiden oordelen per control, met bewijsverwijzing |
| 60–75 | Formuleer minstens drie observaties of gaps. Let op bronacceptatie, beheertoegang, netwerkdiensten en de dekking van alle adresfamilies en paden. | Bevindingen, restrisico en beslisvraag |
| 75–90 | Schrijf voor de eigenaar op wat is aangetoond, wat niet, en wat eerst moet gebeuren. | Kort managementadvies |

**Bewijsbasis.** Werk uitsluitend met gepubliceerd, gesaneerd bewijs: de [mastertestmatrix](../../../../MASTER-TEST-MATRIX.csv), het [M04-dossier](../../../../M04-Network-Citadel/README.md), de [gesaneerde fase 22](../../../../M04-Network-Citadel/M04-Bewijsvoering/22_CORE_C3_LAN_WAN_OT/), de [M04-bewijsgrenzen](../../../../M04-Network-Citadel/M04-GAPS.md) en het [netwerkontwerp](../../../../../Architectuur/NETWERKONTWERP.md). Ruwe logs en captures zijn niet publiek. Twee lessen uit deze casus: een capture bewijst alleen iets voor verkeer dat binnen het capturefilter viel, en een geslaagde blokkade zegt niets over stromen die niet zijn getest. Een open bewijsvraag wordt een actie voor de eigenaar, geen aanname. Een nieuwe live proef vraagt een afzonderlijk besluit.

**Normgebruik.** Clausules 4–10 van [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) behandelen het ISMS. Annex A levert referentiecontrols voor de risicobehandeling. [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html) geeft implementatierichtlijnen. Verifieer de precieze normtekst in de beschikbare editie en registreer beperkte toegang.

Gebruik [C02](../../C02_Risk_Management/README.md) voor risico en behandeling en [C07](../../C07_Hardening_Config_Change/README.md) voor baseline en wijzigingsbewijs. Leg voor elk van de [zeven methodiekvragen](../../../README.md#methodiek-m05) de bevinding, bewijsbeperking of gemotiveerde N/A vast. De oefening eindigt bij het managementadvies.

**Exitcriteria.** Het [assessment](CONTROL-ASSESSMENT-TEMPLATE.md) bevat scope, één risico, drie gemotiveerde mappings, gescheiden oordelen met bewijs, minimaal drie observaties en restrisico. Het [managementrapport](MANAGEMENT-REPORT-TEMPLATE.md) geeft de beslisvraag en beperkingen. De beoordelaar laat integrale compliance en milestoneacceptatie open. De ingevulde [werkversie](CONTROL-ASSESSMENT.md) en het [concept-managementadvies](MANAGEMENT-REPORT.md) staan hieronder.

## Voortgang en afsluitdossier · 24 november 2026

**IN PROGRESS**; vijfdelige kennistraining afgerond (5/5); controlassessment IN PROGRESS, eigenaarreview PENDING. Geen live tests; 05.6 en 05.7 PENDING. Exacte normtekst NOT VERIFIED. Geen nieuwe risicoacceptatie, M04- of milestone-PASS.

- [Onderzoeksdossier · Nederlands (PDF, 11 pagina's)](M05-MINI-01-Educatief-Afsluitdossier.pdf)
- [Research report · English (PDF, 11 pages)](M05-MINI-01-IT-OT-Network-Segmentation-EN.pdf)
- [Leerresultaten en feedback](LEERRESULTATEN.md)
- [Controlassessment, werkversie](CONTROL-ASSESSMENT.md)
- [Managementadvies, concept](MANAGEMENT-REPORT.md)
- [Herbruikbaar afsluitmodel](../../../EDUCATIEVE-AFSLUITSTRUCTUUR.md)

Alle weergegeven IP- en MAC-adressen in de PDF zijn uitsluitend synthetisch, geen echte netwerkidentificatoren of bewijs. IPv4 documentatierange 192.0.2.0/24, lokaal beheerde unicast-MAC's. Geen herleidbare echte mapping.

### Bronnen
- [Gesaneerde M04-testmatrix, peilcommit 24-11-2026](https://github.com/SamAsgar/Hybrid-Theory-Public/blob/8989e267225aa3075a6534772e14041eb6d1b83f/Portfolio/M04-Network-Citadel/M04-AC04-AC07-TESTMATRIX.csv)
- [M04-overzicht](../../../../M04-Network-Citadel/README.md)
- [M05-methodiek en kaderselectie](../../../README.md)
- [ISO/IEC 27001:2022 (catalogus)](https://www.iso.org/standard/27001)

