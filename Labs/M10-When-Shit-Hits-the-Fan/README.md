# M10 — When Shit Hits the Fan | Reversible Crisis Integration Test

**Mission ID:** M10 · **Mission issue:** [#93](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/93) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 3 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

Eén geïsoleerde, omkeerbare crisis als integratieproef voor detectie, herstel en regressie. Voorkeurscasus V1: geïsoleerde uitval van de domeincontroller met herstel via M02 (RTO 4 uur, RPO 24 uur).

## Scope en afhankelijkheden

Gebruikt gevalideerde bouwstenen uit [M02](../M02-Phoenix-Recovery/README.md), identity, monitoring en de toepasselijke [M04](../M04-Network-Citadel/README.md)-regressie. Klokbron en reviewvenster worden vooraf vastgelegd (voorstel: maximaal twee seconden klokverschil).

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M10-AC03 · Forensische gereedheid | KO | Forensische gereedheid | Tijdafwijkingen binnen vooraf vastgelegde grens; relevante logbronnen en retentie dekken het gehele scenario, hashes en herkomst reproduceerbaar. | Nog geen geregistreerde test |
| M10-AC04 · Omkeerbare crisis | KO | Incidentrespons | Eén vooraf geautoriseerd scenario met classificatie, rollen, escalatie, preflight, abort en daadwerkelijk aangetoonde rollback. Voorstel DC-uitval → M02-restore binnen geïsoleerde scope. | Nog geen geregistreerde test |
| M10-AC05 · Incidentcyclus | Regulier | Incidentrespons | Detectie, triage, containment, herstel en toepasselijke regressie in de juiste volgorde onderbouwd. Afwijkingen krijgen eigen finding. | Nog geen geregistreerde test |
| M10-AC06 · Hersteldoelen | Regulier | Herstel | Geldende vooraf vastgelegde scenario-RTO/RPO daadwerkelijk behaald. Gemiste norm blijft open tot geslaagde herhaling of rechtmatige scopewijziging. | Nog geen geregistreerde test |
| M10-AC07 · Incidentrapport | Regulier | Incidentrespons | Gereviewd rapport bevat besluiten, herstelresultaten, lessons learned, restrisico en behandeling van alle echte findings; verholpen finding vereist hertest. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Complexere IT/OT/cloudcrisissen en grootschalige integratie (V3).

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | Nog geen. De tijd- en DNS-bouwstenen (M04-F20/F21) staan nog op een ontwerpbesluit. |
| Gepland (via de AC's hierboven) | Forensische gereedheid (tijd, logretentie, hashes vóór start); runbook met abort en aangetoonde rollback; gereviewd incidentrapport met hertest van elke verholpen finding. |

## Bewijs en projectlogs

Nog geen missiegebonden bewijs of projectlog. Bewijs wordt pas gepubliceerd na uitvoering, sanering en review.

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
