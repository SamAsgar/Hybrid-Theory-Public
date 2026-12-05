# Integrated Management System

**Publieke uitleg.** Hybrid-Theory oefent met een *gesimuleerd* geïntegreerd managementsysteem (IMS). Het is geen gecertificeerd of operationeel ISMS, BCMS of AIMS. De onderliggende registers blijven privé (niet publiek): risicobehandeling, controlbibliotheek en hertestregistratie.

## Idee

Organisaties combineren vaak meerdere managementsystemen: informatiebeveiliging, continuïteit en tegenwoordig ook AI. Die delen dezelfde beheercyclus: scope bepalen, risico's beoordelen, maatregelen kiezen, werking toetsen en verbeteren. Een IMS gebruikt daarvoor één set risico's, controls en bewijs, met per norm een eigen *annex* voor de specifieke eisen. Dat voorkomt dubbel werk, maar maakt ook zichtbaar wanneer één zwakke schakel meerdere systemen tegelijk raakt.

## De gedeelde cyclus

1. **Scope en context.** De Project Owner bepaalt welke (gesimuleerde) organisatie, activiteiten en systemen meedoen.
2. **Risico en behandeling.** Eén risicobeeld voor alle annexen.
3. **Besluiten.** Owner-besluiten staan in het [besluitenlog](../../../Governance/BESLUITENLOG.md).
4. **Werking toetsen.** Hertests volgen de [mastertestmatrix](../../MASTER-TEST-MATRIX.csv).
5. **Audit en managementreview.** Dat blijven afzonderlijke beslismomenten; een lab-oefening vervangt ze niet.

## Annexen

| Annex | Kernvraag | Stand |
|---|---|---|
| ISMS · ISO/IEC 27001 | Welke controls zijn voor de vastgestelde scope nodig, en waarom? | MINI-01 onderzoekt netwerksegmentatie. Een volledige Statement of Applicability is open. Leg per control keuze, motivatie, implementatie en bewijs vast zodra de scope is besloten. |
| BCMS · ISO 22301 | Welke kritieke activiteiten, hersteldoelen en oefeningen dragen continuïteit? | Toepasselijkheid open. [M02](../../M02-Phoenix-Recovery/README.md) levert herstelbewijs zodra dat er is. Uitspraken over herstel zijn begrensd zolang de herstelproef van M04-AC09 open staat. |
| AIMS · ISO/IEC 42001 | Welke AI-systemen, rollen, impact en toezicht vallen in scope? | Toepasselijkheid open. [M05 AI Cadence](../../M05-AI-Cadence/README.md) en de [AI-werkafspraken](../../../Governance/AI_WERKAFSPRAKEN.md) zijn de ingangen voor inventarisatie. |

ISO/IEC 27002:2022 biedt interpretatieguidance bij de controls ([ISO](https://www.iso.org/standard/75652.html)). Het [Framework Intelligence Archive](../Framework-Intelligence-Archive/README.md) volgt amendementen die de ISMS-context raken.
