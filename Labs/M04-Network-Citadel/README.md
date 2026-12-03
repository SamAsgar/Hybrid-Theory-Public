# M04 — Network Citadel | Gesaneerde bewijsvoering

**Project:** Hybrid-Theory (publieke repository)  
**Missie:** M04 Network Citadel  
**Periode van de evidence:** 30 oktober t/m 21 november 2026  
**Status:** uitvoering en verificatie deels open (`M04-CORE = IN PROGRESS`)  
**Evidence:** **261 aanwezige gesaneerde PNG-afgeleiden** in fasen 01–20; 265 geregistreerd. Eén beeld ontbreekt sinds de oorspronkelijke publicatie; drie dubbele of laagwaardige beelden zijn bij de curatie van 3 december 2026 uit publicatie gehaald. Fase 21 voegt 51 gereconstrueerde contextweergaven (*CONTEXT EVIDENCE*) toe (52 geregistreerd) en fase 22 nog eens 38. Totaal **350 publieke PNG’s en één OT-pcap**.  
**Classificatie:** PUBLIC · gesaneerde afgeleiden · de originelen blijven uitsluitend privé

> Dit is een gecontroleerde, gesaneerde migratie van de private M04-bewijsset. Elk beeld is onomkeerbaar pixelgemaskeerd: IP-, MAC- en IPv6-adressen, hostnames, gebruikersnamen, lokale paden, sessiecookies, VM- en segmentnamen en apparaat-ID's zijn verwijderd. Waar een officiële alias bestaat, staat die in de maskering, zoals `PFSENSE_MGMT_IP` of `PLC01_OT_IP`. Overige waarden zijn als `REDACTED_*` gemarkeerd. Zie het [saneringsrapport](M04-SANITIZATION-REPORT.md).

## 1. Doel

De netwerkarchitectuur en IT/OT-segmentatie van Hybrid-Theory documenteren en verifiëren. Dat omvat VMware VMnet, pfSense, OpenPLC/PLC01, FUXA, Modbus TCP, het beheerpad vanaf de host, firewallregels, NAT/port-forwarding, diagnostiek, logging en regressietests.

**Fasen 01–22:** [M04-Bewijsvoering](M04-Bewijsvoering/README.md).

## 2. Navigatie

- [M04-testmatrix AC04/AC07 (CSV)](M04-AC04-AC07-TESTMATRIX.csv)

- [Alle 210 screenshots met beschrijving en bewijsgrens](M04-EVIDENCE-INDEX.md)
- [Galerij: 19 fasen, elk met beelden en toelichting](M04-GALERIJ.md)
- [GAP-analyse en openstaande verificaties](M04-GAPS.md)
- [Saneringsrapport en publicatieverantwoording](M04-SANITIZATION-REPORT.md)
- [SHA-256-manifest van de gepubliceerde afgeleiden](M04-SHA256SUMS.txt)
- [Evidence-register (CSV)](M04-EVIDENCE.csv)
- [15 november: FUXA-vervolgonderzoek](M04-Bewijsvoering/19_FUXA_followup/ADDENDUM-2026-11-15.md)
- [19 november: OT-segmentatie, pfSense en PLC/HMI-regressie](M04-Bewijsvoering/20_OT_segmentation_and_regression/README.md) · [aanvullend saneringsrapport](M04-Bewijsvoering/20_OT_segmentation_and_regression/M04-PHASE20-SANITIZATION-REPORT.md)

## 3. Technische keten

1. **Baseline:** oorspronkelijke LAB- en NAT-tests, interface-overzichten en voorlopige verbindingen.
2. **Inrichting:** VMware-adapters, PLC01/OpenPLC, FUXA/Modbus, de OT-interface op pfSense en firewallregels.
3. **Migratie:** snapshots, aanpassing van het OT-netwerk, routes en NAT/port-forwarding.
4. **Verificatie:** werkende en niet-werkende netwerkpaden, pfSense-logs, PowerShell-connectiviteitstests en FUXA-tags.

**Belangrijk:** een screenshot van een configuratie bewijst niet dat verkeer werkelijk werd toegestaan of geblokkeerd. Een historische PASS op het NAT-netwerk bewijst geen werkende situatie na de OT-migratie.

## 4. Resultaten en bewijsgrenzen

| Onderdeel | Wat deze collectie toont | Acceptatiestatus |
|---|---|---|
| AC01–AC03 (historische testketen) | PLC-runtime en FUXA/Modbus-configuratie of testuitvoer op de oorspronkelijke topologie | Historische resultaten zijn niet automatisch representatief na de migratie |
| AC04 (OT-segmentatie) | OT-interface op pfSense, regels en VMnet-/routingwerk | Volledige end-to-end OT-isolatie **PENDING** |
| AC07 (allow/deny) | Regels, logvensters en diagnostiek | Integrale acceptatie **PENDING**. Zie de [testmatrix](M04-AC04-AC07-TESTMATRIX.csv) voor de status per stroom. |
| NAT/beheerpad | NAT en port-forwarding, routes, geslaagde en mislukte tests | Alleen de zichtbaar geteste afzonderlijke paden zijn onderbouwd |
| AC05/06/08 | Voorbereidende context rond Wazuh, GNS3 en Suricata | **Geen complete acceptatie-PASS aangetoond** |
| FUXA 15 november | Groene PLC01-MOTOR-indicator, statuswaarde `5`, tags `Motor_Start` en `Motor_Running` tonen `0` | Live Modbus-readback en AC02-regressie **PENDING** |

## 5. Concrete troubleshootingvoorbeelden

- `Screenshot 2026-11-11 181110.png`: `TcpTestSucceeded=False` voor `PLC01_OT_IP:1881`. Dit blijft een mislukte bereikbaarheidstest, geen PASS.
- `Screenshot 2026-11-11 185224.png`: geslaagde verbinding naar `PFSENSE_MGMT_IP` via het Host-only-netwerk op poorten `1881` en `8080`. Deze test alleen bewijst geen PLC01-route en geen OT-port-forward.
- `M04-EV-206` t/m `M04-EV-210`: de FUXA-connector toont configuratie, statuscode en motortags, maar nog geen reproduceerbare `0→1→0`-overgang van PLC-waarden.

## 6. Integriteit en herkomst

- De gepubliceerde PNG's zijn **afgeleiden**, geen originelen. Ze zijn uitsluitend gemaakt door pixels te maskeren en opnieuw op te slaan als RGB-PNG zonder metadata (geen EXIF- of tekst-chunks).
- De SHA-256-waarden in de index, de fase-README's, de CSV en het [manifest](M04-SHA256SUMS.txt) horen bij deze **publieke afgeleiden**. Hashes van de private originelen worden bewust niet gepubliceerd.
- De oorspronkelijke bestandsnamen (datum en tijd van de opname) en de indeling in 20 fasen zijn behouden. Daardoor blijft de chronologische samenhang met de private bron traceerbaar zonder die bron bloot te geven.
- **Hersanering 3 december 2026:** alle publieke PNG's zijn opnieuw afgeleid. Twaalf fase-20-beelden kregen extra maskers op browsertabbladen, adresbalken, firewalllogregels en regelrijen. Elk authentiek screenshot kreeg onderaan een zichtbare strook *SANITIZED EVIDENCE* die geen technische inhoud bedekt. De 51 fase-21-weergaven zijn gereconstrueerde tekstweergaven en dragen in plaats daarvan het label *CONTEXT EVIDENCE*; zij gelden uitsluitend als contextbewijs. Daardoor zijn alle SHA-256-waarden en bestandsgroottes vernieuwd.
- Maskeringen bevatten alleen aliassen of `REDACTED_*`-labels. Waar een eerdere publieke versie de waarde nog toonde, is een neutraal `REDACTED_*`-masker gebruikt in plaats van een assetalias. De koppeling tussen echte waarden en aliassen blijft privé, zoals het [publicatiebeleid](../../Governance/PUBLICATIEBELEID.md) voorschrijft.

## 7. Evidence-aanvulling 19 november 2026

De [nieuwe fase-20-galerij](M04-Bewijsvoering/20_OT_segmentation_and_regression/README.md) bevat 55 met SSOT-aliassen gesaneerde beelden van PLC/HMI-regressie, firewalllogs en gerichte LAB→OT-, OT→LAB- en egress-tests. Dit zijn afgebakende deelresultaten: integrale AC04/AC07 blijft **PENDING** en handmatige privacy-/bewijsreview is nog vereist.

## 8. CORE C2 — 20 november 2026

[Gesaneerd sessielog](../../Projectlogboeken/2026-11-20-m04-core-c2-netwerkvalidatie.md) · [Open verificatiepunten](M04-GAPS.md#c2-netwerkvalidatie--20-november-2026). De C2-log registreert aanvullende gescopeerde netwerkresultaten. De fase-20-galerij is de afzonderlijke beeldset van 19 november. M04-CORE is **IN PROGRESS**.

De [fase-21-reeks](M04-Bewijsvoering/21_CORE_C2_firewall_and_isolation/README.md) bevat de chronologisch geordende CORE C2-opnamen van 20 november 2026, met een eigen manifest en saneringsrapport.


## M04-CORE C3 | 21 november 2026 — gesaneerde testdelta

**F13–F15 · scoped PASS vanaf de geteste beheer-VM.** De LAN-regel blokkeerde TCP/502, TCP/22 en TCP/44818. De OT-eindtellers voor TCP/22 en TCP/44818 zijn nul. Voor TCP/502 is het LAN-bloklog beschikbaar. Beide tijdelijke hostroutes zijn verwijderd en Cockpit is weer bereikbaar via Host-only.

**F24 · scoped PASS voor TCP/502 en TCP/8080.** pfSense ontving zes SYN-pakketten op de gesimuleerde WAN-grens, drie per doelpoort. De IPv4-default-deny blokkeerde ze alle zes. De gelijktijdige, op bron, doel en beide poorten gefilterde OT-capture bevat nul pakketten. **M04-CORE IN PROGRESS · Milestone 01 open · AC04/AC07 integraal PENDING.** [Gesaneerd daglog](../../Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md)

[Managementtestlog 21 november](../../Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md) · [Open gaps](M04-GAPS.md) · [M04 Issue](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/45).

[Fase 22 · 38 beelden met beschrijvingen, manifest en OT-pcap](M04-Bewijsvoering/22_CORE_C3_LAN_WAN_OT/README.md)

## AC05 · vervolg op de vaste SIEM-reservering

Op 27 november is vanaf één OT-HMI naar één SIEM via IPv4/TCP getest. TCP/1514 maakte verbinding en leverde een PASS-log op. TCP/1515, TCP/443 en TCP/55000 gaven elk een timeout met bijpassende BLOCK-logs. **P2 TESTED / scoped PASS.** Agentregistratie, eventontvangst en FIM zijn nog open. **AC05 PENDING.** [P2-uitvoeringslog](../../Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md) · [P2-bewijsbeperkingen](../../Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md#aanvullende-bewijsbeperkingen-uit-het-p2-tekstarchief). De CORE-testmatrix F01–F25 behandelt AC04/AC07 en bevat geen acceptatie van deze EXT-tests.

## AC05 P3/P4 · vervolg 27 november

**P3/P4 TESTED / scoped PASS:** één HMI-agent is op de Wazuh-manager geregistreerd en offline vanaf een read-only ISO geïnstalleerd. De pakketstatus is installed; de agentservice is inactive. Sleutelimport, actieve verbinding, eventingestie en FIM blijven **PENDING**. AC05 integraal **PENDING**. De P2-stand hierboven is een historische momentopname. Geen originele nieuwe beelden gepubliceerd of meegeteld in de galerij. [Gesaneerd uitvoeringslog](../../Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md).
