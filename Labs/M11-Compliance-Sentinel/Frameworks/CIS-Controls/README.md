# CIS Controls · 8.1

> Publieke, gesaneerde afgeleide van het interne frameworkdossier. Interne control-ID's, risicorecords, remediatiecampagnes, runregistratie en bewijsidentiteiten blijven privé (niet publiek). Dit dossier is geen audit-, compliance- of conformiteitsuitspraak.

## Framework Overview

CIS · M04 pilot. De casus betreft geselecteerde requirements voor de gesimuleerde OT-omgeving. Overige requirements zijn niet beoordeeld. [Officiële bron](https://www.cisecurity.org/controls/v8-1)

## Current Assurance Status

Review open · hertest vereist. De beschreven technische implementatie heeft afgebakende waarnemingen. Onafhankelijke controlverificatie en beoordeling van de volledige requirements staan open.

| Control | Requirement | Mapping | Onderbouwing en gap |
| --- | --- | --- | --- |
| privé (niet publiek) | 12.2 | PARTIAL | Veilig ontwerp van de netwerkinfrastructuur. De historische WAN-proef dekt twee bestemmingspoorten. Overige zones en actuele werking vereisen beoordeling. |

## Bewijsgrens

De bronverdicts hieronder volgen de publieke [mastertestmatrix](../../../MASTER-TEST-MATRIX.csv). M11 wijzigt geen verdicts van de technische missie.

| Test | AC | Bronverdict | Publieke samenvatting | Vervolg |
| --- | --- | --- | --- | --- |
| M04-F01 | AC04; AC07 | EXISTING-TESTED / EVIDENCE-REVIEW-PENDING | Gerichte blokkade gerapporteerd. | Scope en onafhankelijke review beoordelen |
| M04-F07 | AC07 | EXISTING-TESTED / EVIDENCE-REVIEW-PENDING | Bereikbaarheid van het geautoriseerde beheerpad gerapporteerd. Authenticatie en TLS buiten scope. | Scope en onafhankelijke review beoordelen |
| M04-F16 | AC04; AC07 | TESTED / SCOPED PASS | Time-out aan clientzijde en bijpassende firewallblokkade voor de getoonde flow. | Hertest vereist |
| M04-F24 | AC04; AC07 | TESTED / SCOPED PASS (twee geteste bestemmingspoorten) | Gesimuleerd WAN-verkeer naar de PLC werd op beide geteste poorten geblokkeerd; de gelijktijdige gefilterde OT-capture telde geen treffers. | Scope en onafhankelijke review beoordelen |

## Mission Contributions

| Missie | Onderbouwde bijdrage | Control | Status |
| --- | --- | --- | --- |
| M04 | Handhaaf toegestane zonegrenzen voor OT-verkeer | privé (niet publiek) | Review open · hertest vereist |

## Risks, Findings & Remediation

De gekoppelde risicorecords en de remediatiecampagne zijn privé (niet publiek). De publiek beschreven bewijsgrenzen staan in [M04-GAPS](../../../M04-Network-Citadel/M04-GAPS.md).

## Next Actions

Herbeoordeel de getroffen isolatieproeven na de AC05-firewallwijziging en laat de mapping onafhankelijk toetsen.

## Evidence & Traceability

[Framework Intelligence Archive](../../Framework-Intelligence-Archive/README.md) · [Frameworkregister](../../Framework-Intelligence-Archive/Master-Framework-Registry.csv) · [Crosswalk](../../Matrices/Framework-Crosswalk.csv) · [Mastertestmatrix](../../../MASTER-TEST-MATRIX.csv) · [M04-dossier](../../../M04-Network-Citadel/README.md) · [Projectlogboeken](../../../../Projectlogboeken/README.md).

Controlbibliotheek, configuratiebronnen, runregistratie en bewijsidentiteiten: privé (niet publiek). Publicatie volgt het [publicatiebeleid](../../../../Governance/PUBLICATIEBELEID.md); de publicatiegates staan **OPEN**.
