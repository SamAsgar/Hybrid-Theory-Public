# Framework Intelligence Archive

**Publieke uitleg.** Het Framework Intelligence Archive (FIA) houdt bij welke editie van een kader M11 gebruikt, wanneer een kader verandert en wat zo'n wijziging betekent voor een lopende beoordeling. De werkregisters van het FIA zijn interne assurance-tooling en blijven privé (niet publiek). Deze pagina beschrijft de methode en toont alleen openbare feiten uit officiële bronnen.

## Waarom een frameworkarchief?

Een controloordeel verwijst altijd naar een bepaalde editie van een norm of wet. Verschijnt er een nieuwe editie of een amendement, of gaat er een toepassingsdatum in, dan kan een eerder oordeel zijn grondslag verliezen. Het FIA maakt die afhankelijkheid zichtbaar. Het voorkomt dat een oordeel stilzwijgend op een verouderde bron blijft steunen.

## Werkwijze

1. **Editie vastleggen.** Leg per casus de gebruikte editie, de uitgever en de officiële bron vast. De uitgever blijft eigenaar van de normtekst.
2. **Wijzigingen volgen.** Controleer amendementen, nationale uitwerking, overgangstermijnen en intrekking. Een onbekende termijn blijft onbekend en wordt niet ingevuld.
3. **Impact beoordelen.** Bepaal per wijziging welke geselecteerde requirements, controls en oordelen worden geraakt.
4. **Hertest bepalen.** Leg vast of een eerder oordeel opnieuw moet worden getoetst. Werk pas daarna de statusweergave bij.
5. **Aankondiging ≠ verplichting.** Een aangekondigde ingangsdatum is op zichzelf geen geldende verplichting. Registreer haar als aankondiging met peildatum.

## Gebruikte edities (M04-pilot)

| Kader | Editie | Uitgever | Officiële bron | Toepassing |
|---|---|---|---|---|
| ISO/IEC 27001 + 27002 | 2022 | ISO/IEC | [iso.org](https://www.iso.org/standard/27001) | M04-pilot · [dossier](../Frameworks/ISO-27001/README.md) |
| CIS Controls | 8.1 | CIS | [cisecurity.org](https://www.cisecurity.org/controls/v8-1) | M04-pilot · [dossier](../Frameworks/CIS-Controls/README.md) |
| NIST Cybersecurity Framework | 2.0 | NIST | [doi.org](https://doi.org/10.6028/NIST.CSWP.29) | M04-pilot · [dossier](../Frameworks/NIST-CSF/README.md) |
| IEC 62443-3-3 | 2013 | IEC | [webstore.iec.ch](https://webstore.iec.ch/en/publication/7033) | M04-pilot · [dossier](../Frameworks/IEC-62443/README.md) |

Alle overige kaders uit het [Framework Register](../README.md#6-framework-register) staan op NOT ASSESSED. Hun editie wordt pas vastgelegd bij de eerste relevante casus.

## Openbare mijlpalen met mogelijke impact

| Kader | Datum | Soort | Betekenis voor M11 |
|---|---|---|---|
| NIST CSF | 2024-02-26 | Publicatie | CSF 2.0 voegt de Govern-functie toe; de pilot gebruikt deze editie. ([bron](https://doi.org/10.6028/NIST.CSWP.29)) |
| ISO/IEC 27001 | 2024-02 | Amendement | Amd 1 betreft de klimaatcontext van het managementsysteem; relevant voor de ISMS-annex van het [IMS](../Integrated-Management-System/README.md). ([bron](https://www.iso.org/standard/88435.html)) |
| CIS Controls | 2024-06-24 | Publicatie | Editie 8.1, gebruikt in de pilot. ([bron](https://www.cisecurity.org/insights/white-papers/cis-critical-security-controls-v8-1)) |
| DORA | 2025-01-17 | Toepassing | Toepassingsdatum volgens art. 64. Toepasselijkheid op een casus is open. ([bron](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)) |

## Wat privé blijft

De gekoppelde impact- en hertestregistratie, de koppeling aan interne control-ID's, configuratiebronnen, runregistratie en bewijsidentiteiten. Publieke uitkomsten staan in de [frameworkdossiers](../Frameworks/ISO-27001/README.md), de [crosswalk](../Matrices/README.md) en de [mastertestmatrix](../../MASTER-TEST-MATRIX.csv).
