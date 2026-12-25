# M04 — Network Citadel | Gesaneerde bewijsvoering

**Project:** Hybrid-Theory (publieke repository)  
**Missie:** M04 Network Citadel  
**Periode van de evidence:** 30 oktober t/m 15 december 2026  
**Status:** uitvoering en verificatie deels open (`M04-CORE = IN PROGRESS`)  
**Evidence:** **261 aanwezige gesaneerde PNG-afgeleiden** in fasen 01–20; 265 geregistreerd. Eén beeld ontbreekt sinds de oorspronkelijke publicatie; drie dubbele of laagwaardige beelden zijn bij de curatie van 3 december 2026 uit publicatie gehaald. Fase 21 voegt 51 gereconstrueerde contextweergaven (*CONTEXT EVIDENCE*) toe (52 geregistreerd) en fase 22 nog eens 38. Fasen 24 en 26 voegen elk twee beelden toe (1 en 5 december) en fase 27 dertien (15 december). Totaal **367 publieke PNG’s en één OT-pcap**.  
**Classificatie:** PUBLIC · gesaneerde afgeleiden · de originelen blijven uitsluitend privé

> Dit is een gecontroleerde, gesaneerde migratie van de private M04-bewijsset. Elk beeld is onomkeerbaar pixelgemaskeerd: IP-, MAC- en IPv6-adressen, hostnames, gebruikersnamen, lokale paden, sessiecookies, VM- en segmentnamen en apparaat-ID's zijn verwijderd. Waar een officiële alias bestaat, staat die in de maskering, zoals `PFSENSE_MGMT_IP` of `PLC01_OT_IP`. Overige waarden zijn als `REDACTED_*` gemarkeerd. Zie het [saneringsrapport](M04-SANITIZATION-REPORT.md).

## Missiestatus en Foundation V1.0 · 9 december 2026

**Mission issue:** [#45](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/45) · **Mission Progress Log:** PLANNED · NOT BASELINED · [Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv)

**Doel.** Een virtueel IT-, LAB- en beheernetwerk aantoonbaar scheiden van een OT-zone met een gesimuleerde PLC en HMI, inclusief geauthenticeerde OT-telemetrie naar de SIEM. **Afhankelijkheden:** M01 levert gastisolatie; de DNS/NTP-bouwstenen F20/F21 dienen later M06 en M10; M11 gebruikt M04 als eerste assurancepilot.

| Werkpakket | Stand (scoped, geen acceptatie) |
|---|---|
| OT-keten AC01–AC03 | Runtime na correctie van de autostart, HMI-uitlezing en geautoriseerd START/STOP op 19 november binnen scope getest; formele bewijsreview open |
| Segmentatie AC04/AC07 | 24 historische F-records en 4 registraties van 4–5 december: gerichte blokkades scoped PASS (F09–F19, F24; F13–F15 vanaf een vervangende bron); F01–F08 bestaand getest met reviewvoorbehoud; F20/F21 historische externe blokkades met status DESIGN-CONFIRM; F22/F23 NO-ROUTE-VERIFIED. Aanvullend: positieve tijdproef naar de OT-firewall scoped PASS (F21-POS); geen resolver op de PLC (F20-CFG) en alleen link-local IPv6 (F22-OBS, F23-OBS) OBSERVED, handhaving niet getest. De passregel van 5 december ontbreekt in het firewallregister. De regressie na P2 en integrale acceptatie staan open |
| Telemetrie AC05 | P1–P4 scoped PASS. Volgens het gedateerde log van 1 december is de agent geauthenticeerd verbonden; de bewijsselectie is op 8 december geïmporteerd (fase 24), intake-review en registratie van P5 blijven PENDING. P6 (FIM van bron tot dashboard) is volgens het privé bijgehouden sessielog op 1 december uitgevoerd; bewijsreview open, status PENDING. De positieve dashboardforwardtest van 1 december wacht afzonderlijk op bewijsreview en opname in de testmatrix |
| Herstel AC09 | Op 5 december overgedragen aan [M02](../M02-Phoenix-Recovery/README.md); status **PENDING** |

### Acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M04-AC01 · OpenPLC-runtime | Regulier | OT-procesbesturing | Na gecontroleerde start/reboot draait het bedoelde programma en is de runtime functioneel. | Tests: M04-BOOT-1, M04-BOOT-2, M04-SAFE. Integrale acceptatie open. |
| M04-AC02 · FUXA-uitlezing | Regulier | OT-procesbesturing | HMI leest bekende PLC-waarde met vastgelegde mapping. Vergelijk waarde aan beide kanten onder dezelfde toestand. | Tests: M04-F25. Integrale acceptatie open. |
| M04-AC03 · Geautoriseerd schrijven | Regulier | OT-procesbesturing | Geautoriseerde HMI-opdracht doorloopt START→STOP (0→1→0), beide toestanden door PLC-readback bevestigd binnen bedoelde scope. | Tests: M04-START-STOP. Integrale acceptatie open. |
| M04-AC04 · IT/OT-segmentatie | KO | Netwerksegmentatie | Alle toepasselijke deny-/allow-flows in de goedgekeurde matrix beoordeeld op juiste bron, route en werkelijk matchende regel. Geen ongeautoriseerde flow. | Testregistratie: 26 TEST-rijen (F01–F06, F09–F24 en F20-CFG, F21-POS, F22-OBS, F23-OBS). Integrale acceptatie open. |
| M04-AC05 · Geauthenticeerde OT-telemetrie | Regulier | Monitoring | P1–P4 consolideren. P5 handmatig geauthenticeerde agent op bestaande TCP/1514, 1515 geblokkeerd. P6 gecontroleerd event en FIM aantoonbaar van bron tot dashboard; isolatieregressie slaagt. | Tests: M04-AC05-G2, M04-AC05-P1, M04-AC05-P3, M04-AC05-P4, M04-AC05-P2-1514, M04-AC05-P2-1515, M04-AC05-P2-443, M04-AC05-P2-55000, M04-AC05-P5, M04-AC05-P6. Integrale acceptatie open. |
| M04-AC07 · Routing en beheer | KO | Netwerksegmentatie | Alle positieve en negatieve beheerpaden en retourroutes stemmen overeen met beleid. VMware-eindstand, bronbesluit F13–15, DNS/NTP F20–21 en IPv6/alternatieve routes F22–23 beoordeeld. | Testregistratie: 28 TEST-rijen (F01–F24 en F20-CFG, F21-POS, F22-OBS, F23-OBS). Integrale acceptatie open. |
| M04-AC09 · Recovery en regressie | KO | Herstel | Herstel afgesproken CORE-baseline geïsoleerd. Controleer configversie, management, PLC/HMI en toepasselijke isolatie na herstel en vergelijk met ouder resultaat. | Tests: M04-RECOVERY. Integrale acceptatie open. |

**Releasegrens — V2 en later:** AC06 (drie subnetten met VPCS-clients in GNS3), AC08 (Suricata naar Wazuh na de M01-capaciteitsgate) en een industriële DMZ.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

### Security controls

| Soort | Inhoud | Test-ID's |
|---|---|---|
| Geïmplementeerd en gericht getest | OT-interface met default deny; bronbeperkte beheerforwards naar HMI en PLC; één OT→SIEM-conduit op TCP/1514 | F01–F19, F24, AC05-P2-* |
| Connectiviteit binnen sessiescope | HMI-agent geauthenticeerd verbonden op 1 december. [Gesaneerde P5-evidence](M04-Bewijsvoering/24_EXT_AC05_P5_agent_health/README.md) op 8 december geïmporteerd. Intake-review, formele registratie en AC05-acceptatie **PENDING** | AC05-P5 |
| Geconfigureerd | Agentautostart ingeschakeld. Persistentie na reboot blijft onbeproefd | AC05-P5 |
| Gepland | FIM-detectie van bron tot dashboard; geïsoleerd CORE-herstel; IPv6-handhaving; IDS (V2) | AC05-P6, RECOVERY, F22–F23 |

### Lessons learned

- Een geslaagde Modbus-test op een tijdelijk NAT-netwerk zegt niets over de latere OT-zone; elke migratie vraagt nieuwe regressie.
- Een mislukte TCP-verbinding is geen bewijs van blokkade: correleer met de firewalllog en een capture aan de doelzijde.
- Een autostart is pas aangetoond na een echte reboot; de eerste reboot faalde (M04-BOOT-1) en blijft zichtbaar.
- Registratie of een TCP-handshake bewijst geen geauthenticeerde agent: controleer beide kanten en vergelijk sleutels alleen via hashes.

## 1. Doel

De netwerkarchitectuur en IT/OT-segmentatie van Hybrid-Theory documenteren en verifiëren. Dat omvat VMware VMnet, pfSense, OpenPLC/PLC01, FUXA, Modbus TCP, het beheerpad vanaf de host, firewallregels, NAT/port-forwarding, diagnostiek, logging en regressietests.

**Fasen 01–22, 24, 26 en 27:** [M04-Bewijsvoering](M04-Bewijsvoering/README.md).

## 2. Navigatie

- [Mastertestmatrix M01–M11 (CSV; M04-TEST- en AC-rijen)](../MASTER-TEST-MATRIX.csv)

- [Alle 372 beeldregistraties met beschrijving en bewijsgrens](M04-EVIDENCE-INDEX.md)
- [Galerij: 25 fasen, met 367 publieke PNG's en toelichting](M04-GALERIJ.md)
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
| AC07 (allow/deny) | Regels, logvensters en diagnostiek | Integrale acceptatie **PENDING**. Zie de [mastertestmatrix](../MASTER-TEST-MATRIX.csv) voor de status per stroom. |
| NAT/beheerpad | NAT en port-forwarding, routes, geslaagde en mislukte tests | Alleen de zichtbaar geteste afzonderlijke paden zijn onderbouwd |
| AC05/06/08 | Voorbereidende context rond Wazuh, GNS3 en Suricata | **Geen complete acceptatie-PASS aangetoond** |
| FUXA 15 november | Groene PLC01-MOTOR-indicator, statuswaarde `5`, tags `Motor_Start` en `Motor_Running` tonen `0` | Live Modbus-readback en AC02-regressie **PENDING** |

## 5. Concrete troubleshootingvoorbeelden

- `Screenshot 2026-11-11 181110.png`: `TcpTestSucceeded=False` voor `PLC01_OT_IP:1881` (synthetisch `10.84.70.13`). Dit blijft een mislukte bereikbaarheidstest, geen PASS.
- `Screenshot 2026-11-11 185224.png`: geslaagde verbinding naar `PFSENSE_MGMT_IP` (synthetisch `10.84.30.5`) via het Host-only-netwerk op poorten `1881` en `8080`. Deze test alleen bewijst geen PLC01-route en geen OT-port-forward.
- `M04-EV-206` t/m `M04-EV-210`: de FUXA-connector toont configuratie, statuscode en motortags, maar nog geen reproduceerbare `0→1→0`-overgang van PLC-waarden.

## 6. Integriteit en herkomst

- De gepubliceerde PNG's zijn **afgeleiden**, geen originelen. Ze zijn uitsluitend gemaakt door pixels te maskeren en opnieuw op te slaan als RGB-PNG zonder metadata (geen EXIF- of tekst-chunks).
- De SHA-256-waarden in de index, de fase-README's, de CSV en het [manifest](M04-SHA256SUMS.txt) horen bij deze **publieke afgeleiden**. Hashes van de private originelen worden bewust niet gepubliceerd.
- De oorspronkelijke bestandsnamen (datum en tijd van de opname) en de oorspronkelijke indeling van fasen 01–20 zijn behouden. Latere registraties zijn als fasen 21, 22, 24, 26 en 27 toegevoegd; daardoor blijft de chronologische samenhang met de private bron traceerbaar zonder die bron bloot te geven.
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

[Fase 24 · AC05 P5, twee beelden](M04-Bewijsvoering/24_EXT_AC05_P5_agent_health/README.md) · [Fase 26 · F21 tijdsynchronisatie, twee beelden](M04-Bewijsvoering/26_CORE_F21_time_sync/README.md) · [Fase 27 · OT-regressie en F19–F21, dertien beelden](M04-Bewijsvoering/27_CORE_OT_regression/README.md)

## AC05 · vervolg op de vaste SIEM-reservering

Op 27 november is vanaf één OT-HMI naar één SIEM via IPv4/TCP getest. TCP/1514 maakte verbinding en leverde een PASS-log op. TCP/1515, TCP/443 en TCP/55000 gaven elk een timeout met bijpassende BLOCK-logs. **P2 TESTED / scoped PASS.** Agentregistratie, eventontvangst en FIM zijn nog open. **AC05 PENDING.** [P2-uitvoeringslog](../../Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md) · [P2-bewijsbeperkingen](../../Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md#aanvullende-bewijsbeperkingen-uit-het-p2-tekstarchief). De CORE-testmatrix F01–F25 behandelt AC04/AC07 en bevat geen acceptatie van deze EXT-tests.

## AC05 P3/P4 · vervolg 27 november

**P3/P4 TESTED / scoped PASS:** één HMI-agent is op de Wazuh-manager geregistreerd en offline vanaf een read-only ISO geïnstalleerd. De pakketstatus is installed; de agentservice is inactive. Sleutelimport, actieve verbinding, eventingestie en FIM blijven **PENDING**. AC05 integraal **PENDING**. De P2-stand hierboven is een historische momentopname. Geen originele nieuwe beelden gepubliceerd of meegeteld in de galerij. [Gesaneerd uitvoeringslog](../../Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md).

## M04 · 15 december 2026

HMI en PLC toonden dezelfde START–STOP-cyclus. F19, F20 en F21 blokkeerden op de drie geteste paden. Beide OT-hosts synchroniseerden met de firewall (`10.84.70.1`, `PFSENSE_OT_IP`). **TESTED / scoped PASS** binnen sessiescope; de historische registerverdicts (waaronder **DESIGN-CONFIRM** voor F20 en F21) blijven ongewijzigd. Een nieuwe rebootproef is niet uitgevoerd. AC04, AC05 en AC07 blijven **PENDING**. [Sessielog](../../Projectlogboeken/2026-12-15-m04-ot-regressie.md) · [Fase 27](M04-Bewijsvoering/27_CORE_OT_regression/README.md)

## M04 · 16 december 2026

PLC01, FUXA01 en pfSense hebben geen routeerbaar IPv6. F22 en F23 zijn daarom niet van toepassing als netwerkpad; de geregistreerde status **NO-ROUTE-VERIFIED** blijft gelijk en handhaving is niet getest. De brede LAN IPv6-allow is uitgeschakeld. De eigenaar accepteert de beheer-VM als representatieve bron voor F13–F15; de verdicts veranderen niet. [Sessielog](../../Projectlogboeken/2026-12-16-m04-ipv6-bron-en-beheer.md)

## M04 · herstelproef AC09

**PENDING.**
