# M02 — Phoenix Recovery

**Onderdeel:** Governance · Disaster Recovery & Resilience  
**Ontwerpversie:** v0.5.1 · 4 november 2026  
**Status:** **DRAFT / TECHNICAL VALIDATION PENDING** · historische ontwerpstand

Phoenix Recovery onderzoekt hoe een hybride IT/OT-lab **onafhankelijk kan worden hersteld** als de primaire host en de lokale herstelomgeving verloren gaan. Het historische ontwerp v0.5.1 combineerde een **afzonderlijke lokale herstelserver** met een **rechtstreeks offsite back-uppad naar Backblaze B2**.

## Actuele leidende architectuur

De actuele publieke M02-architectuur is **Foundation V1.0**: herstel van maximaal vier assets uit twee onafhankelijke, versleutelde providers. De publieke mission-README bevat de Foundation-doelen en acceptatiecriteria; de herstelarchitectuur en technische validatie blijven **PLANNED / NOT BASELINED**.

## Document

- [**M02 Phoenix Recovery — Herstelarchitectuur v0.5.1**](M02_PHOENIX_RECOVERY_v0.5.1.md): doel, twee back-uppaden, Mermaid-topologieën, dreigingsbeeld, CAT/ACE v0.4, herstelafhankelijkheden en test-/bewijsplan.
- [**M02 Phoenix Recovery — Foundation V1.0**](../../Labs/M02-Phoenix-Recovery/README.md): actuele leidende architectuur en acceptatiecriteria.

Het ontwerp v0.5.1 hierboven blijft als historische ontwerpstand bewaard en is niet de actuele Foundation-baseline.

## Beoordelingsstatus (historisch ontwerp v0.5.1)

| Onderwerp | Stand |
|---|---|
| Architectuur B geselecteerd | **Ja, ontwerpbesluit v0.5.1 (historisch; niet de actuele leidende architectuur)** |
| Lokale en offsite recovery geïmplementeerd | **Niet aangetoond** |
| Restic-restore en B2-immutability bewezen | **Nee, tests gepland** |
| RTO daadwerkelijk gemeten | **Nee** |
| Onafhankelijke audit of certificering | **Nee** |

De documentatie beschrijft **wat is gekozen en wat nog bewezen moet worden**. Er worden geen toekomstige acties als afgeronde werkzaamheden gepresenteerd.