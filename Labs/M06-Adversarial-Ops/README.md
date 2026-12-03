# M06 — Adversarial Ops | Authorized Defensive Validation

**Mission ID:** M06 · **Mission issue:** [#89](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/89) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 3 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

Eén geautoriseerde, omkeerbare defensieve validatie van detectie en eerste triage met uitsluitend goedaardige testsignalen. Voorgestelde drempel: detectie én eerste triage binnen vijf minuten, binnen een vooraf vastgelegd venster.

## Scope en afhankelijkheden

Start pas met passende M01-capaciteit en -isolatie, M04-netwerkisolatie en AC05-telemetrie, en een aantoonbaar herstelbare range. [M10](../M10-When-Shit-Hits-the-Fan/README.md) bezit het volledige crisisverloop.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M06-AC01 · Geautoriseerde range | KO | Netwerksegmentatie | Owner keurt scope, stopgrenzen en isolatie goed. Negatieve bereikbaarheid naar baseline, host-LAN en internet: nul ongeautoriseerde verbindingen, positieve meetcontrole werkt. | Nog geen geregistreerde test |
| M06-AC02 · Schone uitgangssituatie | KO | Herstel | Herstel de afgebakende range vóór het scenario naar vastgelegde schone staat. Bevestig identiteit, relevante configuratie en functionele check. | Nog geen geregistreerde test |
| M06-AC03 · Telemetrie | Regulier | Monitoring | In-scope Windows-, Linux- en securitybron leveren vooraf gekozen onschuldige testevents aan Wazuh, met bron en bruikbare tijdstempel. | Nog geen geregistreerde test |
| M06-AC04 · Beoordeling | Regulier | Dreigingsanalyse | Inventariseer één afgebakende dreiging of configuratiezwakte met verwachte control, bron, blootstelling en toetsbare hypothese. | Nog geen geregistreerde test |
| M06-AC05 · Scenario en voorspelling | Regulier | Detectie | Eén geautoriseerde, omkeerbare defensieve validatie met vooraf geregistreerde hypothese. Gebruik goedaardige testsignalen binnen de scope, vergelijk voorspelling met observatie. | Nog geen geregistreerde test |
| M06-AC06 · Detectie en triage | Regulier | Detectie | Verwachte preventie/detectie en eerste triage binnen vooraf bevroren venster. Gemiste detectie levert een finding; na correctie moet dezelfde hertest slagen. | Nog geen geregistreerde test |
| M06-AC07 · Afhandeling | Regulier | Incidentrespons | Elke werkelijk gevonden afwijking heeft eigenaar en behandeling, gesloten verbeteringen hebben geslaagde hertest. Ook nul waarnemingen zijn controleerbaar gerapporteerd. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Uitgebreidere emulatie en hunting.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | Nog geen. De vereiste telemetriebouwsteen (M04-AC05) is in uitvoering. |
| Gepland (via de AC's hierboven) | Geïsoleerde range met negatieve bereikbaarheidsproef; schone uitgangssituatie; telemetrie van Windows, Linux en securitybron naar de SIEM; hertest na elke gemiste detectie. |

## Bewijs en projectlogs

[M04-AC05-logs](../../Projectlogboeken/README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv)

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
