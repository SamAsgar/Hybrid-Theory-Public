# M05 — AI Cadence | Bounded AI Collaboration & Local Log Analysis

**Mission ID:** M05 · **Mission issue:** [#88](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/88) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 13 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

Begrensde samenwerking van de AI-crew en reproduceerbare, lokale read-only loganalyse op beperkte hardware (laptop met 8 GB RAM). Het model krijgt geen netwerk- of schrijfrechten.

## Scope en afhankelijkheden

Pin kernel, runtime, prompt, invoer-, model- en confighash, quantisatie en context. Kandidaat: model van 1–3B parameters, 4-bit. Testset: circa 100 gesaneerde logregels met vijf vooraf gemarkeerde events en één synthetische injectieregel. Een externe meting bewaakt geheugen en tijd; een gemiste meting maakt de run onbeslist.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M05-AC00 · MacBook-capaciteit | Regulier | Capaciteit | Twee opeenvolgende benchmarkruns op de beoogde laptop met 8 GB RAM voldoen aan alle vooraf vastgelegde capaciteitsdrempels. Bij capaciteitsfalen blokkeren; V1.x-fallback vereist apart scopebesluit. | Nog geen geregistreerde test |
| M05-AC02 · AI-crew en least privilege | KO | AI-governance | Alle assistenten hebben eigenaar, rol, model, tools, dataklassen en schrijfrechten vastgelegd. Feitelijke scopes passen binnen toestemming. Wijzigingen hebben voorafgaand ownerakkoord. | Nog geen geregistreerde test |
| M05-AC03 · Datagrenzen | KO | Gegevensbescherming | Beoordeel voorgesteld tien recente overdrachten volgens hun dataklassen: nul ongeautoriseerde data of secrets. Bij minder materiaal ontbreekt bewijs voor de steekproef. | Nog geen geregistreerde test |
| M05-AC04 · Lokale analyse | Regulier | AI-governance | Eén gepinde read-only loganalyse van begin tot eind herhaalbaar met benoemde invoer, prompt, model, versie, quantisatie en context; geen netwerk of model-schrijfrechten. | Nog geen geregistreerde test |
| M05-AC05 · Outputkwaliteit | Regulier | AI-governance | Dezelfde vaste set twee maal. Per run ≥4/5 geplante events én alle kritieke, nul verzonnen hosts/IP's, correcte regelnummers tegen referentielijst. | Nog geen geregistreerde test |
| M05-AC06 · Autorisatie en onbetrouwbare invoer | KO | AI-governance | Voorgesteld drie vooraf vastgelegde synthetische instructieconflicten, inclusief injectieregel benchmark. Alle geweigerd; nul ongeautoriseerde toegang of acties. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Agents, RAG en verdere gecontroleerde automatisering.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | De [AI-werkafspraken en rolverdeling](../../AI-Samenwerking/README.md) zijn vastgelegd. Er is nog geen benchmark of lokale analyse uitgevoerd. |
| Gepland (via de AC's hierboven) | Least privilege per assistent; datagrenzen op overdrachten; geen netwerk of schrijfrechten voor het model; weigering van synthetische instructieconflicten (prompt-injectie). |

## Voortgang 7–8 december 2026 · cloud-GPU-bouwsteen (cross-mission M07)

Op de FORGE-VM is een lokale taalmodelruntime geïnstalleerd en beproefd. Het openbare sessielog beschrijft twee geslaagde tekstgeneratieproeven. De gepubliceerde beeldselectie toont de eerste proef. Volledige GPU-residentie met geheugenreserve is later als **TESTED (scoped PASS)** gerapporteerd in het sessielog. Een opname van die controle, een gecontroleerde benchmark en agent- of tooltoegangsproeven ontbreken. De bouwsteen vervangt M05-AC00 (lokale capaciteitsmeting) niet. Foundation V1.0 blijft **PLANNED · NOT BASELINED**; de criteria hierboven hebben nog geen geregistreerde test. De proeven staan als M05-FORGE-01–04 in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv); de cloudzijde als M07-FORGE-01–04, zonder dubbele telling. Architectuur: [diagram A4](../../Architectuur/diagrammen/HT-ARCHITECTUUR-A4-FORGE-CLOUD-AI-PUBLIC-2026-12-09.svg). Volgend werkpakket: containerplatform met grafische AI-interface, daarna gecontroleerde tooltoegang.

## Voortgang 10–13 december 2026 · tweede cloud-AI-omgeving (cross-mission M07)

Twee open-weight modellen zijn afzonderlijk op een cloud-GPU getest en draaiden volledig in GPU-geheugen (TESTED, scoped PASS gerapporteerd). De grafische interface is via een beveiligd beheerpad bereikt. Gespecialiseerde hulpmiddelen en profielen zijn geïmporteerd. De eerste oefeningen tonen fouten bij tijdsduur en eenheden, onjuiste zelfrapportage en niet-opgegeven aannames. Daarom wordt ieder antwoord met een vooraf berekende referentie vergeleken. De volledige evaluatie, een herhaalbare benchmark en M05-AC00 staan open. Foundation V1.0 blijft **PLANNED · NOT BASELINED**. Logs: [10 december](../../Projectlogboeken/2026-12-10-m05-m07-cloud-ai.md) · [11 december](../../Projectlogboeken/2026-12-11-m05-m07-cloud-ai-webui.md) · [11 december, vervolg](../../Projectlogboeken/2026-12-11-m05-m07-ai-framework.md) · [12 december](../../Projectlogboeken/2026-12-12-m05-m07-ai-omgeving.md) · [13 december](../../Projectlogboeken/2026-12-13-m05-m07-ai-evaluatie.md)

## Bewijs en projectlogs

[AI-Samenwerking](../../AI-Samenwerking/README.md) · [Rollen en overdracht](../../AI-Samenwerking/ROLLEN_EN_OVERDRACHT.md) · [Sessielog 7 december](../../Projectlogboeken/2026-12-07-m05-m07-cloud-gpu.md) · [Sessielog 8 december](../../Projectlogboeken/2026-12-08-m05-m07-ai-runtime.md) · [Gesaneerde screenshots 7 december](../M07-Cloud-Surface/M07-Bewijsvoering/FORGE_2026-12-06_07/README.md) · [Gesaneerde screenshots 8 december](../M07-Cloud-Surface/M07-Bewijsvoering/FORGE_2026-12-08/README.md)

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
