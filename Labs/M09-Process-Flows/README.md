# M09 — Process Flows | Leaver Process Assurance

**Mission ID:** M09 · **Mission issue:** [#92](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/92) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 3 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

Eén Leaver-keten van geautoriseerd vertrekbesluit tot gecontroleerde afsluiting van alle in-scope toegang. Voorgestelde intrektermijn: binnen 15 minuten na het geautoriseerde vertrek.

## Scope en afhankelijkheden

[M08](../M08-Socially-Awkward-Engineering/README.md) bezit het menselijke besluit, M09 de procesketen. [M03](../M03-Identity-Dominion/README.md) en [M07](../M07-Cloud-Surface/README.md) leveren de effectieve AD- en cloudrechten.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M09-AC01 · Leaver-model | Regulier | Procesbeheersing | End-to-end BPMN van melding tot sluiting met proceseigenaar, systemen, rollen, functiescheiding, gegevens- en controlpunten. Alle in-scope rechten in de testlijst. | Nog geen geregistreerde test |
| M09-AC02 · Intrekking | KO | Toegangsbeheer | Na bevoegd vertrekbesluit faalt AD-login en zijn álle in-scope Azure RBAC-/Arc-rechten binnen het vooraf goedgekeurde venster ingetrokken. | Nog geen geregistreerde test |
| M09-AC03 · Overgeslagen stap | Regulier | Procesbeheersing | Een bewust gesimuleerde achtergebleven machtiging wordt ontdekt, als finding behandeld en ingetrokken; herhaling bevestigt weigering. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Onboarding, change, supply chain en ERP-processen.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | Nog geen. |
| Gepland (via de AC's hierboven) | End-to-end BPMN met functiescheiding en controlpunten; aantoonbare intrekking van AD-login en cloudrechten; detectie van een bewust achtergelaten machtiging. |

## Bewijs en projectlogs

Nog geen missiegebonden bewijs of projectlog. Bewijs wordt pas gepubliceerd na uitvoering, sanering en review.

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
