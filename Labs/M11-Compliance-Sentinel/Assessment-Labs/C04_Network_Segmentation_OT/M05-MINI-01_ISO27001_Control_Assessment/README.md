# M05-MINI-01 · ISO 27001 Control Assessment — M04 Network Segmentation

**C04 · IN PROGRESS · 90 minuten (planning, niet gemeten)**

Onderzoek of de firewall het risico van ongeautoriseerde communicatie vanuit de IT-, LAB-, beheer- en WAN-zone naar de PLC en de HMI beheerst. Leer een control te vertalen naar een toetsbaar criterium en de conclusie te begrenzen tot de werkelijk bemeten route, bron, poort en periode.

| Minuten | Werkstap | Vastleggen |
|---|---|---|
| 0–15 | Teken de trust boundary. Onderscheid directe routes, geautoriseerde beheerforwards en verkeer binnen OT. Benoem dreiging, impact en risico-eigenaar. | Scope en één risicorecord |
| 15–35 | Motiveer per control toepasselijkheid, doel en criterium. Onderzoek beveiliging van de netwerkgrens (A.8.20), overeengekomen beveiliging van netwerkdiensten (A.8.21) en zonescheiding (A.8.22). | Drie controlregels met normversie en interpretatiegrens |
| 35–60 | Vergelijk ontwerp met configuratie. Koppel voor F13–F15 en F24 de testbron, het tijdvenster, het firewalllog en de OT-capture. Benoem per geteste poort welk verkeer zichtbaar kon zijn. | Drie afzonderlijke oordelen per control met bewijs-ID |
| 60–75 | Registreer minstens drie onderbouwde observaties of gaps. Weeg bronacceptatie, beheertoegangsbeleid, DNS/NTP, IPv6 en de open AC04/AC07. Benoem restrisico, eigenaar en beslisvraag. | Bevindingenregister en gescopeerd oordeel |
| 75–90 | Vat de gedekte flows, ontbrekende dekking en geprioriteerde acties samen voor de eigenaar. | Kort managementadvies |

**Bewijsbasis.** Begin bij de [mastertestmatrix](../../../../MASTER-TEST-MATRIX.csv), het [M04-dossier](../../../../M04-Network-Citadel/README.md), de [gesaneerde fase 22](../../../../M04-Network-Citadel/M04-Bewijsvoering/22_CORE_C3_LAN_WAN_OT/), de [M04-bewijsgrenzen](../../../../M04-Network-Citadel/M04-GAPS.md) en het [netwerkontwerp](../../../../../Architectuur/NETWERKONTWERP.md). Ruwe logs, captures en interface-identificatoren zijn privé (niet publiek). Noteer de gebruikte commit. Controleer of de capturefilter alle geteste poorten dekte; een poort buiten het filter levert geen capturebewijs. Behandel een open bewijsvraag als actie voor de eigenaar. Een nieuwe live proef vereist afzonderlijk akkoord.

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

