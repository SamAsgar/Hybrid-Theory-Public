# M02 — Phoenix Recovery | Backup, Recovery & Disaster Resilience

**Mission ID:** M02 · **Mission issue:** [#43](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/43) · **Foundation V1.0:** PLANNED · NOT BASELINED · **Peildatum:** 9 december 2026
**Publicatievorm:** gesaneerde afgeleide van de canonieke privébron; geen adressen, credentials of interne tooling.

## Doel

Kunnen kritieke labservices na een verstoring gecontroleerd, onafhankelijk en met aantoonbare integriteit worden hersteld, zonder afhankelijk te zijn van de getroffen primaire host? Foundation V1.0 beperkt dat tot dataherstel voor maximaal vier assets uit twee onafhankelijke, versleutelde cloudkopieën.

## Scope en afhankelijkheden

Bouw eerst de storagefunctie van [M07](../M07-Cloud-Surface/README.md). RTO wordt gemeten van vastgestelde uitval tot geverifieerde dienstverlening; RPO van uitval terug tot het werkelijk consistente herstelpunt. De herstelserver valt buiten de herstelketen. M02 levert herstelbewijs aan M03 (domeincontroller), M04 (pfSense) en M10.

## Foundation V1.0 · acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M02-AC01 · Hersteldoelen en retentie | Regulier | Herstel | Scope maximaal vier assets. Leg eigenaar, herstelvolgorde en retentie vast. RTO/RPO in uren: DC 4/24, pfSense 1/24, Linux 4/24, projectrepository 1/24. Na kritieke wijziging nieuwe backup. | Nog geen geregistreerde test |
| M02-AC02 · Twee onafhankelijke kopieën | KO | Back-up | Van alle gekozen assets twee versleutelde kopieën bij A en B. A Azure, B bij voorkeur B2 na techniek-/kostentoets. B gebruikt afzonderlijke niet-Entra-identiteit. Beperkte bevoegdheden, retentie/verwijderbescherming en checksumcontrole aantonen. | Nog geen geregistreerde test |
| M02-AC03 · Onafhankelijke bootstrap | KO | Herstel | Start vanaf schone machine met runbook, geautoriseerde recoverycredentials en sleutelmateriaal buiten lab én beide providers. Verkrijg toegang tot het vereiste herstelpunt. | Nog geen geregistreerde test |
| M02-AC04 · Herstel uit beide providers | KO | Herstel | Uit A één complete VM geïsoleerd functioneel herstellen binnen doel. Uit B minimaal de afgesproken kleinere dataset terughalen en alle hashes vergelijken. Meet uitval → werkende dienst en uitval → werkelijk consistent herstelpunt. | Nog geen geregistreerde test |
| M02-AC05 · pfSense-restore | Regulier | Herstel | Herstel afgeschermde pfSense uit de backup met onafhankelijke bootstrap; interfaces, management en overeengekomen allow/deny-regels functioneel juist; ≤1h RTO en ≤24h RPO. | Nog geen geregistreerde test |
| M02-AC06 · Repositoryherstel | Regulier | Herstel | Herstel de canonieke projectrepository met governance, registers en geselecteerde gepinde evidence. Alle vereiste refs en hashes resolven gelijk; dienst leesbaar binnen 1h en consistent herstelpunt ≤24h. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Alle acht VM’s, volledige VM-restore uit beide providers en failover.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

## Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd en getest | Nog geen. De geïsoleerde herstelproef van M04 (M04-AC09, test M04-RECOVERY) is op 5 december aan M02 overgedragen en blijft PENDING ([sessielog](../../Projectlogboeken/2026-12-05-ac09-overdracht-phoenix-recovery.md)). Herstelarchitectuur, dreigingsmodel en testmatrix (T1–T6, T12) bestaan alleen als ontwerp. |
| Gepland (via de AC's hierboven) | Twee versleutelde kopieën bij gescheiden providers met eigen identiteit; retentie en verwijderbescherming; herstel vanaf een schone machine; pfSense- en repositoryherstel binnen 1 uur RTO. |

## Bewijs en projectlogs

[Historisch ontwerp v0.5.1 en beoordelingsstatus](../../Governance/M02-Phoenix-Recovery/README.md) · [Onderzoeksdag 4 november](../../Projectlogboeken/2026-11-04-onderzoeksdag-phoenix-recovery-private-cloud.md) · [AD-herstelgrens](../../Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md)

## Lessons learned

- Een snapshot of een gekopieerde VM-map is geen back-up zolang er geen geslaagde restore is aangetoond ([Wazuh-herstellog](../../Projectlogboeken/2026-11-04-wazuh-siem-deployment-en-herstel.md)).
- Object Lock beschermt tegen verwijdering, niet tegen diefstal van leesbare data van een gecompromitteerd endpoint; vertrouwelijkheid, integriteit en beschikbaarheid apart toetsen.

---

[Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv) · [Roadmap](../../Projectlogboeken/ROADMAP.md) · [Statuslegenda](../../Governance/STATUSLEGENDA.md)
