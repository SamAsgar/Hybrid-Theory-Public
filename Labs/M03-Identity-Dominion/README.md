# M03 — Identity Dominion | Hybrid Identity & Access Management

**Mission ID:** M03 · **Mission issue:** [#44](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/44) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 3 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

On-premises domeinidentiteit, autorisatie en herleidbare identity-events: AD DS, DNS, domain join, rollen en rechten, GPO en beveiligingslogging.

## Scope en afhankelijkheden

Bouwt op de VM- en netwerkgrenzen van [M01](../M01-Hypervisor-Fortress/README.md) en [M04](../M04-Network-Citadel/README.md). M03-AC05 levert het technische autorisatiebewijs aan [M08](../M08-Socially-Awkward-Engineering/README.md); M03 en M07 leveren effectieve rechten aan [M09](../M09-Process-Flows/README.md). M02 kan later DC-herstelbewijs leveren.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M03-AC01 · AD en DNS | Regulier | Identiteit | Domeincontroller biedt AD DS en interne DNS; client resolveert vooraf gekozen interne naam en correcte DC-SRV-record. | Nog geen geregistreerde test |
| M03-AC02 · Join en login | Regulier | Identiteit | Geselecteerde client is aantoonbaar lid van het domein, een bedoelde domeingebruiker kan inloggen, identiteit en DC zijn herleidbaar. | Nog geen geregistreerde test |
| M03-AC03 · OU en RBAC | Regulier | Toegangsbeheer | Leg eigenaar, OU, groepen, rollen en verwachte toegang vast. Testmatrix omvat voorgesteld minimaal drie toegestane en drie geweigerde combinaties. | Nog geen geregistreerde test |
| M03-AC04 · Beheer en GPO | KO | Toegangsbeheer | Gescheiden beheer/dagaccounts, geen beheerrechten voor dagaccount; voorstel maximaal twee benoemde Domain Admins. Controleer gpresult binnen/buiten OU en werking van lockout op testaccount. | Nog geen geregistreerde test |
| M03-AC05 · Autorisatie | KO | Toegangsbeheer | Alle toegestane handelingen uit de matrix slagen en alle verboden handelingen worden geweigerd op de bedoelde resource; geen ongeautoriseerde toegang. | Nog geen geregistreerde test |
| M03-AC06 · Identitytelemetrie | Regulier | Monitoring | Voor afgesproken login, mislukte login, accountaanmaak en groepswijziging matchen events, actor, object en tijd. Gebruik bijpassende events 4624/4625/4720/4728. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Hybride Entra-integratie, PAM en uitgebreidere identitytests.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | Windows Server 2025 met AD DS en DNS, domain join van een Windows 11-client en GPO zijn op 1 november binnen de beschreven scope getest. Die historische claims houden hun bewijsgrenzen en tellen niet als acceptatie van M03-AC01/AC02. |
| Gepland (via de AC's hierboven) | RBAC-testmatrix met toegestane en geweigerde combinaties; gescheiden beheer- en dagaccounts; lockout; identity-events 4624/4625/4720/4728 met actor, object en tijd. |

## Bewijs en projectlogs

[AD/DNS/domain join/GPO](../../Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) · [Installatie Windows Server](../../Projectlogboeken/2026-10-28-installatiemedia-en-windows-server-installatie.md) · [Windows Server 2025-componentbewijs](<../VMware/Windows%20Server%202025/>) · [Windows 11 Client](<../VMware/Windows%2011%20Client/>)

## Lessons learned

- Installeer een domeincontroller eerst zonder netwerk en koppel pas na een isolatie- en adresontwerp.
- Een geslaagde login is pas identiteitsbewijs als de bijbehorende DC-log en het object herleidbaar zijn.

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
