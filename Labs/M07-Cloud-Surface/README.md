# M07 — Cloud Surface | Bounded Hybrid Cloud

**Mission ID:** M07 · **Mission issue:** [#90](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/90) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 13 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

Eén beperkte hybride cloudomgeving met gecontroleerde identiteit, netwerk, storage en workload, binnen een maandplafond van €30 inclusief btw.

## Scope en afhankelijkheden

M07 levert de storagebouwsteen voor [M02](../M02-Phoenix-Recovery/README.md); M02 levert waar de scope overeenkomt herstelbewijs terug. Kostenramingen omvatten werkelijk volume, retentie, egress en btw. Waarschuwingen kunnen vertraagd zijn; controleer maandelijks en na teardown opnieuw.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M07-AC01 · Kosten en teardown | KO | Kostenbeheersing | Maandplafond €30 incl. btw (15 Azure, 10 B2, 5 restore). Begroting uit werkelijk volume/retentie/egress, actual 50/80/100 en forecast 100% waar beschikbaar. Bij 80% akkoord vóór nieuwe betaalde resources. | Nog geen geregistreerde test |
| M07-AC02 · Cloudidentity | KO | Identiteit | Beheer-MFA aantoonbaar, dagelijks account geen subscription Owner, benodigde RBAC beperkt tot goedgekeurde scope; toegestane en verboden actie gecontroleerd. | Nog geen geregistreerde test |
| M07-AC03 · Cloudnetwerk | KO | Netwerksegmentatie | VNet, subnetten, routes en NSG matchen de scope; negatieve publieke inkomende proef levert nul niet-goedgekeurde toegang; toegestane test als meetcontrole. | Nog geen geregistreerde test |
| M07-AC04 · Veilige storage | Regulier | Gegevensbescherming | A heeft private toegang conform scope, encryptie en soft delete; ongeautoriseerde toegang geweigerd, toegestane toegang en logging aangetoond. | Nog geen geregistreerde test |
| M07-AC05 · Workload | Regulier | Cloudworkload | Eén afgebakende workload levert afgesproken functie met geautoriseerde identity. Storage mag dezelfde workload zijn. | Nog geen geregistreerde test |
| M07-AC06 · Hybride integratie | Regulier | Hybride integratie | Eén goedgekeurde on-prem/cloud-integratie werkt onder minimale rechten; logging, toegang, terugdraaien en herstelroute aantoonbaar. Arc op één VM zonder betaalde extensies is kandidaat. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Multicloud-netwerken, IaC, containers en private cloud.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en gericht getest | Afzonderlijke cloud-GPU-bouwsteen FORGE met positieve beheerproeven. De documentatie vermeldt geen VPN, peering, Arc of hybride koppeling met het lab. Integrale bereikbaarheid blijft ongetest. |
| Ontwerp | HT-C-010 en de Azure-voorbeeldtopologie zijn gepland. |
| Gepland (via de AC's hierboven) | Beheer-MFA en beperkte RBAC; NSG's met negatieve inkomende proef; private storage met encryptie en soft delete; één hybride integratie onder minimale rechten. |

## Voortgang 7–8 december 2026 · cloud-GPU-bouwsteen (cross-mission M05)

Cloudcompute, netwerk en opslag zijn ingericht. Eén positieve SSH-sleutellogin en één positieve desktoplogin via SSH-tunnel zijn **TESTED (scoped PASS gerapporteerd)**. De desktopdienst is op loopback waargenomen. Wachtwoordbeleid en exclusieve externe toegang blijven open. De browserstart is alleen in het sessielog gerapporteerd. Extern browsen is nog niet beproefd. Automatische afsluiting is geconfigureerd en een gestopte compute-toestand is eenmalig gerapporteerd vóór handmatige start. Werkelijke kosten, teardown, effectieve firewallregels, negatieve toegangsproef, identity, opslag en hybride integratie blijven **PENDING**. Infrastructure as code valt onder V2 en later. Foundation V1.0 blijft **PLANNED · NOT BASELINED**, zonder AC-acceptatie; de criteria hierboven hebben nog geen geregistreerde test. De proeven staan als M07-FORGE-01–04 in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv); de AI-zijde als M05-FORGE-01–04. Architectuur: [diagram A4](../../Architectuur/diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.svg).

## Voortgang 10–13 december 2026 · tweede cloud-AI-omgeving (cross-mission M05)

Een aanvullende cloud-GPU-container is ingericht en later opnieuw opgebouwd. Beheerlogin met sleutel, een negatieve wachtwoordproef en GPU-berekeningen zijn **TESTED (scoped PASS gerapporteerd)**. Persistente opslag en een opstartprocedure zijn voorbereid. Een eerste hersteltest was gedeeltelijk geslaagd; applicatiegegevens konden in een lege map worden teruggezet. Volledige herbouw, toegangsgrenzen, identity, kosten en stopverificatie blijven **PENDING**. Foundation V1.0 blijft **PLANNED · NOT BASELINED**. Logs: [10 december](../../Projectlogboeken/2026-12-10-m05-m07-cloud-ai.md) · [12 december](../../Projectlogboeken/2026-12-12-m05-m07-ai-omgeving.md) · [13 december](../../Projectlogboeken/2026-12-13-m05-m07-ai-evaluatie.md)

## Bewijs en projectlogs

[Voorbeeldtopologie](../../Projectlogboeken/2026-10-31-voorbeeldtopologie-hybride-cloud.md) · [Voorbeeldmodel](../../Architectuur/VOORBEELDMODEL-HYBRIDE-TOPOLOGIE-AZURE-GRATIS.md) · [Sessielog 7 december](../../Projectlogboeken/2026-12-07-m05-m07-cloud-gpu.md) · [Sessielog 8 december](../../Projectlogboeken/2026-12-08-m05-m07-ai-runtime.md) · [Gesaneerde screenshots 7 december](M07-Bewijsvoering/FORGE_2026-12-06_07/README.md) · [Gesaneerde screenshots 8 december](M07-Bewijsvoering/FORGE_2026-12-08/README.md)

## Lessons learned

- Budgetalarmen stoppen kosten niet automatisch; daarom is het kostenplafond een KO-criterium met eigen controles.

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
