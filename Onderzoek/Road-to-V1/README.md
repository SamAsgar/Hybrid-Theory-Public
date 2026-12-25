# Road to V1.0 | Hybrid-Theory

**[Open het volledige plan (PDF, 26 pagina's)](HT-ROAD-TO-V1-PUBLIC.pdf)**

Dit plan laat zien hoe elf missies samen naar versie 1.0 werken. Per chapter staat wat eerst klaar moet zijn, welke proef erbij hoort en welke onderdelen van het lab het raakt. Peildatum: 25 december 2026.

> Dit is een plan. Een genoemde proef is pas uitgevoerd als er gepubliceerd bewijs bij staat. De actuele stand staat in het [Mission Dashboard](../../Labs/README.md) en de [mastertestmatrix](../../Labs/MASTER-TEST-MATRIX.csv).

## Missiematrix

Lees van links naar boven: de missie links levert iets dat de missie bovenaan nodig heeft.

[![Missiematrix van elf bij elf. In totaal 63 harde en 19 zachte relaties tussen de missies](matrices/HT-ROAD-TO-V1-MISSIEMATRIX.svg)](matrices/HT-ROAD-TO-V1-MISSIEMATRIX.svg)

<details>
<summary>Dezelfde matrix als tabel</summary>

| Levert aan → | M01 | M02 | M03 | M04 | M05 | M06 | M07 | M08 | M09 | M10 | M11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **M01** | – | 2 | 2 | 1 |  | 2 | 2 |  | 1 zacht |  | 1 + 1 zacht |
| **M02** | 2 | – | 1 | 1 zacht | 1 | 1 zacht |  |  | 1 | 2 | 1 + 1 zacht |
| **M03** |  | 3 | – |  | 1 + 1 zacht |  | 1 zacht | 1 | 2 | 2 | 1 + 1 zacht |
| **M04** |  | 1 | 2 | – |  | 2 zacht | 1 |  | 1 | 3 | 2 + 1 zacht |
| **M05** |  | 1 |  |  | – | 1 zacht |  | 1 zacht | 2 |  | 2 + 1 zacht |
| **M06** |  |  |  |  |  | – |  |  |  | 2 zacht | 2 |
| **M07** |  | 3 | 1 zacht |  | 3 |  | – |  | 1 + 1 zacht |  | 3 |
| **M08** |  |  |  |  | 1 zacht |  |  | – | 1 |  | 2 |
| **M09** |  |  |  |  |  |  |  |  | – |  | 2 |
| **M10** |  |  |  |  |  |  |  |  |  | – | 2 |
| **M11** |  |  |  |  |  |  |  |  |  | 1 | – |

Een getal is het aantal harde voorwaarden. Een zachte relatie helpt of toetst, maar houdt de start niet tegen.

</details>

## Zes golven en het kritieke pad

Twaalf chapters vormen samen het kritieke pad. Loopt een van die chapters uit, dan schuift de vrijgave mee.

[![Alle 65 chapters per missie en golf, met de twaalf chapters op het kritieke pad rood omrand](matrices/HT-ROAD-TO-V1-GOLVEN.svg)](matrices/HT-ROAD-TO-V1-GOLVEN.svg)

## Componentmatrix

Wijzigt een component, bijvoorbeeld de firewall, dan laat de kolom zien welke chapters opnieuw getest moeten worden.

[![Componentmatrix met 65 chapters, 30 gedeelde componenten en 261 koppelingen](matrices/HT-ROAD-TO-V1-COMPONENTMATRIX.svg)](matrices/HT-ROAD-TO-V1-COMPONENTMATRIX.svg)

## Kerngetallen

| Missie | Waar het over gaat | Chapters | Criteria | Vaste KO |
|---|---|---:|---:|---:|
| **M01** Hypervisor Fortress | Capaciteit, isolatie en hardening van de labhost | 4 | 4 | 2 |
| **M02** Phoenix Recovery | Back-up en bewezen herstel uit twee onafhankelijke kopieën | 6 | 8 | 3 |
| **M03** Identity Dominion | Active Directory, rechten en noodtoegang, lokaal en in de cloud | 5 | 8 | 2 |
| **M04** Network Citadel | IT/OT-segmentatie met pfSense, OpenPLC, FUXA en Wazuh | 5 | 7 | 3 |
| **M05** AI Cadence | AI-samenwerking meten, begrenzen en herstelbaar maken | 13 | 9 | 3 |
| **M06** Adversarial Ops | Afgesloten oefenomgeving voor aanval, detectie en triage | 5 | 8 | 2 |
| **M07** Cloud Surface | Cloudbasis met vaste budgetten, isolatie en opruiming | 5 | 8 | 3 |
| **M08** Socially Awkward Engineering | Misleiding herkennen en verzoeken onafhankelijk verifiëren | 4 | 8 | 1 |
| **M09** Process Flows | Offboarding en begrensde automatisering met noodstop | 7 | 5 | 1 |
| **M10** When Shit Hits the Fan | Crisisoefeningen, van uitval tot verbeterregister | 5 | 7 | 2 |
| **M11** Compliance Sentinel | Onafhankelijke beoordeling en vrijgave van V1.0 | 6 | 5 gates | – |

Van de 65 chapters horen er 59 bij V1.0. Twee lopen na de release door en vier zijn optioneel. De 56 criteria uit de mastertestmatrix blijven gelden. Het plan voegt er 16 toe, samen 72. Twee criteria worden KO zodra de bijbehorende automatisering draait (M05-AC08 en M09-AC04). Over M03-AC08 beslist de Project Owner na de proef.

Bij tien uur per week is de verwachte doorlooptijd 48 weken. Dat is een raming, geen deadline.

## Wat hier niet in staat

Interne besluitnotities, ticketnummers, persoonlijke kosten, accountgegevens, details over noodtoegang en actuele open bevindingen zijn weggelaten. De documenten in deze map bevatten geen netwerkadressen. [Vrijgavebesluit PUB-DEC-006](../../Governance/BESLUITENLOG.md#pub-dec-006)

Alle matrices zijn ook als PNG beschikbaar in de map [matrices](matrices/).
