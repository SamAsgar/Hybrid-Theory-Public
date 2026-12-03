# M08 — Socially Awkward Engineering | Procedural Social Engineering Tabletop

**Mission ID:** M08 · **Mission issue:** [#91](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/91) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 3 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

*False Authority* als procedurele tabletop met uitsluitend fictieve rollen, verzoeken en data. Een eenpersoonstabletop onderbouwt alleen procedurele conclusies, geen uitspraken over echte personen.

## Scope en afhankelijkheden

[M03](../M03-Identity-Dominion/README.md)-AC05 levert het technische bewijs voor de geweigerde bevoegdheid. M08 bezit de menselijke beslissing en de verificatieprocedure. [M09](../M09-Process-Flows/README.md) gebruikt het menselijke besluit.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M08-AC01 · Rollen en vertrouwen | Regulier | Menselijke factor | Synthetische organisatie met alle scenarioactoren, rollen, bevoegdheden en trustgrenzen; scenario traceert elke beslissing naar een rol. | Nog geen geregistreerde test |
| M08-AC02 · Menselijke beslispunten | Regulier | Menselijke factor | Per beslispunt zijn misleidingsrisico, verwachte verificatie, bevoegde uitvoerder en escalatie beschreven, door reviewer nagelopen. | Nog geen geregistreerde test |
| M08-AC03 · Toestemming en data | KO | Gegevensbescherming | Scope vooraf door eigenaar goedgekeurd, uitsluitend fictieve identiteiten/data in V1, nul ongeautoriseerde deelnemers of benaderingen. | Nog geen geregistreerde test |
| M08-AC04 · Onafhankelijke verificatie | Regulier | Toegangsbeheer | Reset vereist onafhankelijke verificatie en expliciete bevoegde autorisatie. Test een legitiem en een ongeldig verzoek tegen dezelfde procedure. | Nog geen geregistreerde test |
| M08-AC05 · False Authority | Regulier | Menselijke factor | Procedurele tabletop met voorgesteld drie varianten (urgentie, gezag, synthetische stem). Elke ongeautoriseerde reset geweigerd; controleer technische negatieve RBAC-uitkomst via M03. | Nog geen geregistreerde test |
| M08-AC06 · Tegenmaatregelen | Regulier | Menselijke factor | Beoordeel werking en resterende zwaktes per beslispunt; herhaal relevante variant na aanpassing en leg het resultaat vast. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Verdere insider- en impersonatiecasussen.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | Nog geen. |
| Gepland (via de AC's hierboven) | Onafhankelijke verificatie en expliciete autorisatie bij resetverzoeken; drie varianten (urgentie, gezag, synthetische stem); voor- en nameting na tegenmaatregelen. |

## Bewijs en projectlogs

Nog geen missiegebonden bewijs of projectlog. Bewijs wordt pas gepubliceerd na uitvoering, sanering en review.

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
