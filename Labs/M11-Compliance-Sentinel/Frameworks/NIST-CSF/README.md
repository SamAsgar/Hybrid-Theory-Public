# NIST Cybersecurity Framework · 2.0

> Publieke, gesaneerde afgeleide van het interne frameworkdossier. Interne control-ID's, risicorecords, remediatiecampagnes, runregistratie en bewijsidentiteiten blijven privé (niet publiek). Dit dossier is geen audit-, compliance- of conformiteitsuitspraak.

## Framework Overview

NIST · M04 pilot. De casus betreft geselecteerde requirements voor de gesimuleerde OT-omgeving. Overige requirements zijn niet beoordeeld. [Officiële bron](https://doi.org/10.6028/NIST.CSWP.29)

## Current Assurance Status

Review open · NOT RUN / hertest vereist. De beschreven technische implementatie heeft afgebakende waarnemingen. Onafhankelijke controlverificatie en beoordeling van de volledige requirements staan open.

| Control | Requirement | Mapping | Onderbouwing en gap |
| --- | --- | --- | --- |
| privé (niet publiek) | PR.IR-01 | PARTIAL | Bescherming tegen ongeautoriseerde logische toegang. De historische WAN-proef dekt twee bestemmingspoorten. Overige zones en actuele werking vereisen beoordeling. |
| privé (niet publiek) | DE.CM-09 | NONE | Transportproef aanwezig. Registratie van agentauthenticatie (P5) staat op PENDING; end-to-end eventcorrelatie (P6) is nog niet uitgevoerd. |

## Bewijsgrens

De bronverdicts hieronder volgen de publieke [mastertestmatrix](../../../MASTER-TEST-MATRIX.csv). M11 wijzigt geen verdicts van de technische missie.

| Test | AC | Bronverdict | Publieke samenvatting | Vervolg |
| --- | --- | --- | --- | --- |
| M04-F01 | AC04; AC07 | EXISTING-TESTED / EVIDENCE-REVIEW-PENDING | Gerichte blokkade gerapporteerd. | Scope en onafhankelijke review beoordelen |
| M04-F07 | AC07 | EXISTING-TESTED / EVIDENCE-REVIEW-PENDING | Bereikbaarheid van het geautoriseerde beheerpad gerapporteerd. Authenticatie en TLS buiten scope. | Scope en onafhankelijke review beoordelen |
| M04-F16 | AC04; AC07 | TESTED / SCOPED PASS | Time-out aan clientzijde en bijpassende firewallblokkade voor de getoonde flow. | Hertest vereist |
| M04-F24 | AC04; AC07 | TESTED / SCOPED PASS (twee geteste bestemmingspoorten) | Gesimuleerd WAN-verkeer naar de PLC werd op beide geteste poorten geblokkeerd; de gelijktijdige gefilterde OT-capture telde geen treffers. | Scope en onafhankelijke review beoordelen |
| M04-AC05-P2 (OT→SIEM, toegestane verbinding) | AC05 | PASS | Gerichte OT→SIEM-verbindingsproef geslaagd met bijpassend firewallevent. | Scope en onafhankelijke review beoordelen |
| M04-AC05-P5 | AC05 | PENDING | Registratie in de mastertestmatrix staat op PENDING; zie het daar genoemde gedateerde projectlog. | Registratie en review door M04 |
| M04-AC05-P6 | AC05 | PENDING | Gecontroleerd FIM-event van bron tot dashboard nog niet uitgevoerd. | NOT RUN |

## Mission Contributions

| Missie | Onderbouwde bijdrage | Control | Status |
| --- | --- | --- | --- |
| M04 | Handhaaf toegestane zonegrenzen voor OT-verkeer | privé (niet publiek) | Review open · hertest vereist |
| M04 | Correlatie van gebeurtenissen van de OT-agent tot in de SIEM | privé (niet publiek) | Review open · NOT RUN / hertest vereist |

## Risks, Findings & Remediation

De gekoppelde risicorecords en de remediatiecampagne zijn privé (niet publiek). De publiek beschreven bewijsgrenzen staan in [M04-GAPS](../../../M04-Network-Citadel/M04-GAPS.md).

## Next Actions

Herbeoordeel de getroffen isolatieproeven na de AC05-firewallwijziging. M04 heeft afzonderlijk akkoord en bewijs nodig voor de registratie van P5-agentauthenticatie en voor P6-eventcorrelatie.

## Evidence & Traceability

[Framework Intelligence Archive](../../Framework-Intelligence-Archive/README.md) · [Frameworkregister](../../Framework-Intelligence-Archive/Master-Framework-Registry.csv) · [Crosswalk](../../Matrices/Framework-Crosswalk.csv) · [Mastertestmatrix](../../../MASTER-TEST-MATRIX.csv) · [M04-dossier](../../../M04-Network-Citadel/README.md) · [Projectlogboeken](../../../../Projectlogboeken/README.md).

Controlbibliotheek, configuratiebronnen, runregistratie en bewijsidentiteiten: privé (niet publiek). Publicatie volgt het [publicatiebeleid](../../../../Governance/PUBLICATIEBELEID.md); de publicatiegates staan **OPEN**.
