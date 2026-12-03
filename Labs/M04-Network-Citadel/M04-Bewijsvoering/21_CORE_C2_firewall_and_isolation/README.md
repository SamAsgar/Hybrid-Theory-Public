# M04 fase 21 — CORE C2 firewall- en isolatietests (20 november 2026)

**51 gepubliceerde gesaneerde weergaven** (52 geregistreerd; één dubbeling is op 3 december 2026 uit publicatie gehaald) · PRIVATE originelen niet opgenomen · **M04-CORE: IN PROGRESS**  
**Status:** F09–F12 en F16–F19 **TESTED / scoped PASS**; F13–F15 **PENDING / DESIGN-CONFIRM**; F20/F21 **DESIGN-CONFIRM**; F22/F23 **NO-ROUTE-VERIFIED**; F24 **CONFIG REVIEWED / SAFE LIVE TEST PENDING**; integrale AC04/AC07-matrix **PENDING**.

[Terug naar M04](../../README.md) · [Fasenoverzicht](../README.md) · [Galerij per fase](../../M04-GALERIJ.md) · [Saneringsrapport](M04-PHASE21-SANITIZATION-REPORT.md) · [Bewijsmanifest](M04-EVIDENCE-PHASE21.csv) · [SHA-256](SHA256SUMS.txt)

## Saneringsmethode en bewijsgrenzen

De openbare PNG's zijn afgeleiden van de private originelen. Geselecteerde woordfragmenten zijn overgenomen; de rest is opnieuw gezet met gecontroleerde technische termen, *officiële aliassen uit de private SSOT* of neutrale maskers. IPv4-, IPv6- en MAC-adressen, gebruikersnamen, machine- en segmentnamen, lokale paden en browsercontext zijn afgeschermd. De privéwaarden en koppeltabel worden niet gepubliceerd. Elk beeld is gemarkeerd als **Gesaneerde weergave**; kolommen kunnen daardoor verspringen en technische nevencontext kan ontbreken.

De opnamen staan chronologisch op tijd (CET). Voor Windows-opnamen komt de tijd uit de oorspronkelijke bestandsnaam; voor de overige opnamen is de bijlagetijd een indicatie en kan de werkelijke opname eerder liggen. Tijden die in een log of terminal zichtbaar zijn, horen bij de getoonde gebeurtenis. Test-ID's staan alleen waar de koppeling bevestigd is. Twee bronopnamen zijn byte-identiek (M04-20261120-015 en -016); beide afgeleiden zijn behouden en de hashes gelden voor de openbare afgeleiden.

Een screenshot, een firewallregel en een connectiviteitstime-out zijn ieder afzonderlijk beperkt bewijs. Configuratiebeelden gelden als contextbewijs. De onderliggende originelen blijven in Private; publicatie is geen onafhankelijke audit of integrale missie-PASS. [C2-projectlog](../../../../Projectlogboeken/2026-11-20-m04-core-c2-netwerkvalidatie.md)

## Bewijsreeks

---

### M04-20261120-001 | 2026-11-20 · LOG

**Onderwerp:** `01-202142-M04-C2.png`  
**Tijd en test-ID:** 20:21:42 CET (bestandsnaam) · —  
**Beschrijving:** pfSense LAN-log met expliciete MGMT-regel voor PLC01/OpenPLC op TCP/8080.  
**Bewijsgrens:** Logweergave van de toegestane beheerregel. TCP-bereikbaarheid is geen authenticatie- of TLS-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `88b78614fd3671e6cb87088f0fed53399a4a32a157d2f6b12768260fba99cc2a`

![M04-20261120-001 | LOG](<01-202142-M04-C2.png>)

---

### M04-20261120-002 | 2026-11-20 · LOG

**Onderwerp:** `02-202155-M04-C2.png`  
**Tijd en test-ID:** 20:21:55 CET (bestandsnaam) · F10  
**Beschrijving:** pfSense LAB-log gefilterd op TCP/22 naar PLC01.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F10 **TESTED / scoped PASS**. LAB-bronbinding op leaseniveau en integrale AC04/AC07 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `b42b1406c259c7734dfb971ef5296c88e05705c22b2cbc7963938bc09439cf2c`

![M04-20261120-002 | LOG](<02-202155-M04-C2.png>)

---

### M04-20261120-003 | 2026-11-20 · LOG

**Onderwerp:** `03-202211-M04-C2.png`  
**Tijd en test-ID:** 20:22:11 CET (bestandsnaam) · F11  
**Beschrijving:** pfSense LAB-log gefilterd op TCP/44818 naar PLC01.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F11 **TESTED / scoped PASS**. Geen listenerbewijs voor TCP/44818; integrale AC04/AC07 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2c62ac88002411cc3db18d1032fe3356fa41d9eff0bb7680a6cc5d6778bde206`

![M04-20261120-003 | LOG](<03-202211-M04-C2.png>)

---

### M04-20261120-004 | 2026-11-20 · LOG

**Onderwerp:** `04-202252-M04-C2.png`  
**Tijd en test-ID:** 20:22:52 CET (bestandsnaam) · F12  
**Beschrijving:** pfSense LAB-log gefilterd op ICMP naar PLC01. De weergave bevat ook oudere logregels.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F12 **TESTED / scoped PASS**. Oudere logregels in beeld tellen niet als nieuwe waarneming.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `ae40dbbb667023759461e149660afb062d62919fd3081f5b7aa101e2b0e8f520`

![M04-20261120-004 | LOG](<04-202252-M04-C2.png>)

---

### M04-20261120-005 | 2026-11-20 · LOG

**Onderwerp:** `05-203056-M04-C2.png`  
**Tijd en test-ID:** 20:30:56 CET (bijlagetijd, indicatie) · F09  
**Beschrijving:** pfSense LAB-log gefilterd op TCP/8080 naar PLC01.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F09 **TESTED / scoped PASS**. LAB-bronbinding op leaseniveau en integrale AC04/AC07 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `636a3d00e8c990667caa7294ee9fd4883baad5b382fc0378974ff1cd4fbab0fa`

![M04-20261120-005 | LOG](<05-203056-M04-C2.png>)

---

### M04-20261120-006 | 2026-11-20 · CONFIG

**Onderwerp:** `06-205657-M04-C2.png`  
**Tijd en test-ID:** 20:56:57 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense LAN-regels voor MGMT-toegang tot FUXA01 en PLC01 en de standaardblokkade richting OT.  
**Bewijsgrens:** Configuratiebewijs van de regelvolgorde; geen bewezen end-to-end blokkade.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4a64041e6dd3d50f3c85bb8f8b85969d07a570e2996263dcd8982e7fa8f22a7a`

![M04-20261120-006 | CONFIG](<06-205657-M04-C2.png>)

---

### M04-20261120-007 | 2026-11-20 · TEST

**Onderwerp:** `07-210015-M04-C2.png`  
**Tijd en test-ID:** 21:00:15 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met routeringsonderzoek naar een OT-adres.  
**Bewijsgrens:** De directe route naar OT koos de fysieke uplink, niet het beheerpad. Ondersteunt dat F13–F15 **PENDING / DESIGN-CONFIRM** blijven.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `729e25d78648b425be36367f7d285ceca0d002bfd5e8ed9cd7c29a924377cb0b`

![M04-20261120-007 | TEST](<07-210015-M04-C2.png>)

---

### M04-20261120-008 | 2026-11-20 · CONFIG

**Onderwerp:** `08-210144-M04-C2.png`  
**Tijd en test-ID:** 21:01:44 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met adapterstatus, IPv4-adressen en VMnet1-routegegevens.  
**Bewijsgrens:** Momentopname van hostadapters en routes; geen test van een verkeersstroom.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `0ba22016d71d12ae4a5f705e428d9bbab15430506dee5eba6b55ea6de9a54a0d`

![M04-20261120-008 | CONFIG](<08-210144-M04-C2.png>)

---

### M04-20261120-009 | 2026-11-20 · CONFIG

**Onderwerp:** `09-210341-M04-C2.png`  
**Tijd en test-ID:** 21:03:41 CET (bestandsnaam) · —  
**Beschrijving:** Lenovo PowerShell met netwerkadapters, IPv4-adressen en routetabel.  
**Bewijsgrens:** Momentopname van hostadapters en routes; geen test van een verkeersstroom.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `08b7562d1f12562b0d32c051dd8702ef15756ae674a563be8c661923face9af1`

![M04-20261120-009 | CONFIG](<09-210341-M04-C2.png>)

---

### M04-20261120-010 | 2026-11-20 · TEST

**Onderwerp:** `10-210425-M04-C2.png`  
**Tijd en test-ID:** 21:04:25 CET (bestandsnaam) · —  
**Beschrijving:** Lenovo PowerShell met VMnet1-routering en HTTPS-probe naar pfSense op TCP/443.  
**Bewijsgrens:** Firewallbeheer bereikbaar via het host-only segment; geen authenticatie- of TLS-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `37292ca4baee2346787e70762527b871480feb474bc978d547c78a81e98023b2`

![M04-20261120-010 | TEST](<10-210425-M04-C2.png>)

---

### M04-20261120-011 | 2026-11-20 · TEST

**Onderwerp:** `11-210949-M04-C2.png`  
**Tijd en test-ID:** 21:09:49 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met HTTPS-probe en begin van de poortcontroles richting pfSense.  
**Bewijsgrens:** De probes hebben het firewalladres als bestemming, niet PLC01; geen bewijs voor F13–F15.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `3546708fa153ab08aff85cc921920a9902f09be0c46e00065f30d3cb356be518`

![M04-20261120-011 | TEST](<11-210949-M04-C2.png>)

---

### M04-20261120-012 | 2026-11-20 · TEST

**Onderwerp:** `12-211033-M04-C2.png`  
**Tijd en test-ID:** 21:10:33 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met controles richting pfSense op TCP/502, TCP/22 en TCP/44818.  
**Bewijsgrens:** Negatieve probes naar het firewalladres toetsen een andere bestemming dan PLC01. F13–F15 blijven **PENDING / DESIGN-CONFIRM**.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `b121c4757f7f0252f5a981feb1e77e68ed5641be96a973367663d6867ea8bf98`

![M04-20261120-012 | TEST](<12-211033-M04-C2.png>)

---

### M04-20261120-013 | 2026-11-20 · TROUBLESHOOT

**Onderwerp:** `13-211736-M04-C2.png`  
**Tijd en test-ID:** 21:17:36 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met route naar MGMT en eerste TCP/8080-poging met shelltypefout.  
**Bewijsgrens:** Shelltypefout; deze poging telt niet mee als testresultaat.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `dd7d1f898db0639aa8e7cc9ccc3363728d417707dec75b2efaeb70f1f9338c77`

![M04-20261120-013 | TROUBLESHOOT](<13-211736-M04-C2.png>)

---

### M04-20261120-014 | 2026-11-20 · TEST

**Onderwerp:** `14-212139-M04-C2.png`  
**Tijd en test-ID:** 21:21:39 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell vergelijkt directe TCP/8080-toegang tot PLC01 met toegang via het pfSense-portforward.  
**Bewijsgrens:** De directe TCP/8080-poging naar `PLC01_OT_IP` mislukt; via het host-only segment en de bronbeperkte beheerforward slaagt TCP/8080. Geen authenticatie- of TLS-PASS; F13–F15 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `36c612767b4d62f2c478c0e1414d291a8b2ca9c3194eead7c1c03425a91e26fe`

![M04-20261120-014 | TEST](<14-212139-M04-C2.png>)

---

### M04-20261120-015 | 2026-11-20 · CONFIG

**Onderwerp:** `15-212349-M04-C2.png`  
**Tijd en test-ID:** 21:23:49 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** OpenPLC-dashboard van de M04-motorsimulatie met runtimelog en luisterpoorten.  
**Bewijsgrens:** Runtimecontext, geen netwerktest. De bronopname is byte-identiek aan die van M04-20261120-016; geen afzonderlijke waarneming.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `e25c31cf36149bdc6da4b3494fbfe09768cf7898e87d1d8a4cc2a7c3b188ce6e`

![M04-20261120-015 | CONFIG](<15-212349-M04-C2.png>)

---

### M04-20261120-016 | 2026-11-20 · CONFIG

**Onderwerp:** `16-212529-M04-C2.png`  
**Publicatie:** beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan 15-212349-M04-C2.png; het origineel blijft privé bewaard)  
**Tijd en test-ID:** 21:25:29 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** OpenPLC-dashboard van de M04-motorsimulatie met runtimelog en luisterpoorten.  
**Bewijsgrens:** Runtimecontext, geen netwerktest. De bronopname is byte-identiek aan die van M04-20261120-015; geen afzonderlijke waarneming.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** vervallen

*Beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan 15-212349-M04-C2.png; het origineel blijft privé bewaard).*

---

### M04-20261120-017 | 2026-11-20 · TEST

**Onderwerp:** `17-213639-M04-C2.png`  
**Tijd en test-ID:** 21:36:39 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met herhaalde route- en TCP/8080-probes richting MGMT.  
**Bewijsgrens:** Een time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-020) ondersteunt dit F16.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `e2d707aaa94c5f78abeb5907741e31e621b24017826ec8c6512e7f8a21f64ca6`

![M04-20261120-017 | TEST](<17-213639-M04-C2.png>)

---

### M04-20261120-018 | 2026-11-20 · TEST

**Onderwerp:** `18-213923-M04-C2.png`  
**Tijd en test-ID:** 21:39:23 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met TCP/8080-probe richting MGMT en zichtbare exitcode.  
**Bewijsgrens:** Een time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-020) ondersteunt dit F16.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `43cd268482858d87d33e6935843f86b1f4b3767db1c51d772fef1e08535c70bb`

![M04-20261120-018 | TEST](<18-213923-M04-C2.png>)

---

### M04-20261120-019 | 2026-11-20 · TEST

**Onderwerp:** `19-214037-M04-C2.png`  
**Tijd en test-ID:** 21:40:37 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met herhaalde TCP/8080-probes richting MGMT en controle van de OpenPLC-service.  
**Bewijsgrens:** Een time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-020) ondersteunt dit F16.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c7b5b255ad839e773bbe32ab3365b3cfce72daccd2d95358b5d62ff99a8088a1`

![M04-20261120-019 | TEST](<19-214037-M04-C2.png>)

---

### M04-20261120-020 | 2026-11-20 · LOG

**Onderwerp:** `20-214259-M04-C2.png`  
**Tijd en test-ID:** 21:42:59 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** pfSense OT-log gefilterd op TCP/8080 met standaardblokkades richting MGMT.  
**Bewijsgrens:** Gelogde default-deny op de OT-ingress voor de getoonde flow: F16 **TESTED / scoped PASS**. Geen volledige OT→MGMT-garantie.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `41b8dd88d2b5f45c15dd60fc06d7abd94cac843141f1053433b71d4029b53111`

![M04-20261120-020 | LOG](<20-214259-M04-C2.png>)

---

### M04-20261120-021 | 2026-11-20 · TEST

**Onderwerp:** `21-215540-M04-C2.png`  
**Tijd en test-ID:** 21:55:40 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** FUXA01-terminal met routecontrole ter voorbereiding op de TCP/443-probe richting MGMT.  
**Bewijsgrens:** Voorbereidende routecontrole; geen testresultaat.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `09a45a6756f6553ad160451a7368df9d1ae3c343e7101f930d3f5ebe868c6b6f`

![M04-20261120-021 | TEST](<21-215540-M04-C2.png>)

---

### M04-20261120-022 | 2026-11-20 · LOG

**Onderwerp:** `22-220225-M04-C2.png`  
**Tijd en test-ID:** 22:02:25 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** pfSense OT-logfilter voor TCP/443 met nul overeenkomende regels in deze opname.  
**Bewijsgrens:** Nul overeenkomende regels in deze opname; op zichzelf geen blokkadebewijs.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `500856336a7adf3618f1120b65321b44bfbfbe7746863a212050d718acaf9183`

![M04-20261120-022 | LOG](<22-220225-M04-C2.png>)

---

### M04-20261120-023 | 2026-11-20 · TROUBLESHOOT

**Onderwerp:** `23-220340-M04-C2.png`  
**Tijd en test-ID:** 22:03:40 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** FUXA01-terminal met route en eerste TCP/443-pogingen met shellsyntaxisfout.  
**Bewijsgrens:** Shellsyntaxisfout; deze pogingen tellen niet mee. F17 gebruikt de daaropvolgende geldige HTTPS-probe (M04-20261120-024).  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d2ad7ab9b290387a823d389bac2e8fca4251ddd26cf85418550312eaf83f1fb8`

![M04-20261120-023 | TROUBLESHOOT](<23-220340-M04-C2.png>)

---

### M04-20261120-024 | 2026-11-20 · TEST

**Onderwerp:** `24-220515-M04-C2.png`  
**Tijd en test-ID:** 22:05:15 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** FUXA01-terminal met HTTPS-probe richting pfSense MGMT op TCP/443 en de weergegeven time-out.  
**Bewijsgrens:** Time-out van de geldige HTTPS-probe. Samen met de OT-log (M04-20261120-025) ondersteunt dit F17; het beheerbeleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2c9e955700ccaf9c9bf78e13e4fc4c13a246d8335dc67176fecb56c569c5f74f`

![M04-20261120-024 | TEST](<24-220515-M04-C2.png>)

---

### M04-20261120-025 | 2026-11-20 · LOG

**Onderwerp:** `25-220617-M04-C2.png`  
**Tijd en test-ID:** 22:06:17 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** pfSense OT-log met TCP/443-regels voor de FUXA01-probe richting pfSense MGMT.  
**Bewijsgrens:** Gelogde BLOCK voor de getoonde flow: F17 **TESTED / scoped PASS**. Het beheerbeleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `411a3d0ea763655a16654df7a0a6e31c5245d030fb607ec93867f24d8c7eafc5`

![M04-20261120-025 | LOG](<25-220617-M04-C2.png>)

---

### M04-20261120-026 | 2026-11-20 · TEST

**Onderwerp:** `26-220814-M04-C2.png`  
**Tijd en test-ID:** 22:08:14 CET (bijlagetijd, indicatie) · F18  
**Beschrijving:** PLC01-terminal met TCP/22-probe richting pfSense OT en de weergegeven time-out.  
**Bewijsgrens:** Time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-027) ondersteunt dit F18; het SSH-beleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `7ee00a5a96f01e9e289098dff960d5d79de7f64ebc2972bab3f8ac1c550566c9`

![M04-20261120-026 | TEST](<26-220814-M04-C2.png>)

---

### M04-20261120-027 | 2026-11-20 · LOG

**Onderwerp:** `27-220959-M04-C2.png`  
**Tijd en test-ID:** 22:09:59 CET (bijlagetijd, indicatie) · F18  
**Beschrijving:** pfSense OT-log met TCP/22-regels voor de PLC01-probe richting pfSense OT.  
**Bewijsgrens:** Gelogde BLOCK voor de getoonde flow: F18 **TESTED / scoped PASS**. Het SSH-beleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `1a6668c4c3c4c92b4f227fe7171a5204d79b3e977c6982b5589cbb5fcfc08768`

![M04-20261120-027 | LOG](<27-220959-M04-C2.png>)

---

### M04-20261120-028 | 2026-11-20 · TEST

**Onderwerp:** `28-221211-M04-C2.png`  
**Tijd en test-ID:** 22:12:11 CET (bijlagetijd, indicatie) · F19  
**Beschrijving:** PLC01-terminal met HTTP-probe naar een externe bestemming op TCP/80.  
**Bewijsgrens:** Time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-029) ondersteunt dit F19.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `48a64c9bd5e31ad5870a84957916d8372871f8a700c7f2089753912eddbe0e6d`

![M04-20261120-028 | TEST](<28-221211-M04-C2.png>)

---

### M04-20261120-029 | 2026-11-20 · LOG

**Onderwerp:** `29-221308-M04-C2.png`  
**Tijd en test-ID:** 22:13:08 CET (bijlagetijd, indicatie) · F19  
**Beschrijving:** pfSense OT-log met TCP/80-regels bij de externe HTTP-probe.  
**Bewijsgrens:** Gelogde BLOCK voor de getoonde bestemming: F19 **TESTED / scoped PASS**. Geen garantie voor andere bestemmingen of protocollen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `b7e6d7cab4cfe3f3fad9ed2048cd5705a40aeddbb92b31d87fd03e366cc6b39a`

![M04-20261120-029 | LOG](<29-221308-M04-C2.png>)

---

### M04-20261120-030 | 2026-11-20 · TEST

**Onderwerp:** `30-221528-M04-C2.png`  
**Tijd en test-ID:** 22:15:28 CET (bijlagetijd, indicatie) · F20  
**Beschrijving:** PLC01-terminal met externe DNS-query op UDP/53 en de weergegeven time-out.  
**Bewijsgrens:** DNS-time-out in de getoonde proef. De goedgekeurde resolver is een ontwerpbesluit: F20 **DESIGN-CONFIRM**.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `f10f3f2ae821ae1a68c4250f934bbaf461d16c111c418dd0a9d50e4139c8b1df`

![M04-20261120-030 | TEST](<30-221528-M04-C2.png>)

---

### M04-20261120-031 | 2026-11-20 · LOG

**Onderwerp:** `31-221808-M04-C2.png`  
**Tijd en test-ID:** 22:18:08 CET (bijlagetijd, indicatie) · F20  
**Beschrijving:** pfSense OT-log met de UDP/53-regel bij de externe DNS-query.  
**Bewijsgrens:** BLOCK waargenomen voor de getoonde DNS-query. F20 blijft **DESIGN-CONFIRM**: het toegestane DNS-ontwerp is nog niet vastgesteld.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5771a9b0168eb3d37215b2d57dac55a86fbf0c7a42eee61bd9f755df1b9d4e3e`

![M04-20261120-031 | LOG](<31-221808-M04-C2.png>)

---

### M04-20261120-032 | 2026-11-20 · TEST

**Onderwerp:** `32-222911-M04-C2.png`  
**Tijd en test-ID:** 22:29:11 CET (bijlagetijd, indicatie) · F21  
**Beschrijving:** FUXA01-terminal met routecontrole en probe naar een externe NTP-bestemming op UDP/123.  
**Bewijsgrens:** UDP kent geen verbindingshandshake; een netcat-succesmelding zonder NTP-antwoord bewijst geen bereikbaarheid. F21 **DESIGN-CONFIRM**.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `70d911bb67fe147d850d780793c6ae55f651f4a605cc9177767a43d23057239c`

![M04-20261120-032 | TEST](<32-222911-M04-C2.png>)

---

### M04-20261120-033 | 2026-11-20 · LOG

**Onderwerp:** `33-223646-M04-C2.png`  
**Tijd en test-ID:** 22:36:46 CET (bijlagetijd, indicatie) · F21  
**Beschrijving:** pfSense OT-log met UDP/123-regels bij de externe NTP-probe.  
**Bewijsgrens:** BLOCK waargenomen voor de getoonde NTP-probe. F21 blijft **DESIGN-CONFIRM**: de goedgekeurde tijdbron is nog niet vastgesteld.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `6402fa80e61468c07f2e7c38ec2e062eca140c250e348caafcf573911dba9473`

![M04-20261120-033 | LOG](<33-223646-M04-C2.png>)

---

### M04-20261120-034 | 2026-11-20 · CONFIG

**Onderwerp:** `34-224123-M04-C2.png`  
**Tijd en test-ID:** 22:41:23 CET (bijlagetijd, indicatie) · F23  
**Beschrijving:** FUXA01-terminal met IPv6-adressen en routes op de interfaces. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4f05f233f0429b0648eecdfcdac2adfccd492d7cf93eb6f3ced47a6fd6f0cd2c`

![M04-20261120-034 | CONFIG](<34-224123-M04-C2.png>)

---

### M04-20261120-035 | 2026-11-20 · CONFIG

**Onderwerp:** `35-224141-M04-C2.png`  
**Tijd en test-ID:** 22:41:41 CET (bijlagetijd, indicatie) · F22  
**Beschrijving:** PLC01-terminal met IPv6-adressen en routes op de OT-interface. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c0594859a407b65837fa8ad690df97843971783013dff533c71292fc7fd6bfd5`

![M04-20261120-035 | CONFIG](<35-224141-M04-C2.png>)

---

### M04-20261120-036 | 2026-11-20 · CONFIG

**Onderwerp:** `36-224331-M04-C2.png`  
**Tijd en test-ID:** 22:43:31 CET (bijlagetijd, indicatie) · F22, F23  
**Beschrijving:** pfSense-interfaceoverzicht met IPv6-link-local-adressen. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `3a6deca033b89f1ec6ba44e7a76a98f2ff49b66c9249c0048971b92ff9903070`

![M04-20261120-036 | CONFIG](<36-224331-M04-C2.png>)

---

### M04-20261120-037 | 2026-11-20 · CONFIG

**Onderwerp:** `37-224748-M04-C2.png`  
**Tijd en test-ID:** 22:47:48 CET (bijlagetijd, indicatie) · F23  
**Beschrijving:** Lenovo PowerShell met IPv6-adressen en IPv6-routes voor VMware- en hostinterfaces. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `9575df976b9c4752ad452b809086fcf730227b5b6ae4d9fc8959991956d3b121`

![M04-20261120-037 | CONFIG](<37-224748-M04-C2.png>)

---

### M04-20261120-038 | 2026-11-20 · CONFIG

**Onderwerp:** `38-225013-M04-C2.png`  
**Tijd en test-ID:** 22:50:13 CET (bijlagetijd, indicatie) · F23  
**Beschrijving:** Lenovo PowerShell met IPv6-routes en een gerichte controle op de IPv6-default route. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `88de7a61c74242cd0251405688854f43fc717ce7534c19427b0075f6d73f6d3d`

![M04-20261120-038 | CONFIG](<38-225013-M04-C2.png>)

---

### M04-20261120-039 | 2026-11-20 · CONFIG

**Onderwerp:** `39-225428-M04-C2.png`  
**Tijd en test-ID:** 22:54:28 CET (bijlagetijd, indicatie) · F22  
**Beschrijving:** CLIENT01 PowerShell met inventarisatie van IPv6-adressen en routes. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5611aae8d8adf72506583c41d1f909af0ac0c8400f93f7a0320f935ba3091347`

![M04-20261120-039 | CONFIG](<39-225428-M04-C2.png>)

---

### M04-20261120-040 | 2026-11-20 · CONFIG

**Onderwerp:** `40-225624-M04-C2.png`  
**Tijd en test-ID:** 22:56:24 CET (bijlagetijd, indicatie) · F22  
**Beschrijving:** CLIENT01 PowerShell met IPv6-routegegevens en controle van de default gateway. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `15502ab9ae921d23ee3acebbf10791023d44651a565be2cd1e9b076994486634`

![M04-20261120-040 | CONFIG](<40-225624-M04-C2.png>)

---

### M04-20261120-041 | 2026-11-20 · CONFIG

**Onderwerp:** `41-230005-M04-C2.png`  
**Tijd en test-ID:** 23:00:05 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van een OT-VM met de netwerkadapter op het geïsoleerde OT LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `94544a540b15e100c65a56c1b8e75d4f9bfcc63902a624ebfd69a2506c48372d`

![M04-20261120-041 | CONFIG](<41-230005-M04-C2.png>)

---

### M04-20261120-042 | 2026-11-20 · CONFIG

**Onderwerp:** `42-230206-M04-C2.png`  
**Tijd en test-ID:** 23:02:06 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van een OT-VM met de netwerkadapter op het geïsoleerde OT LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5fea6367c2428910db79757a72a41c678e8d4f013707dfddb0f3d63b5980dd3d`

![M04-20261120-042 | CONFIG](<42-230206-M04-C2.png>)

---

### M04-20261120-043 | 2026-11-20 · CONFIG

**Onderwerp:** `43-230312-M04-C2.png`  
**Tijd en test-ID:** 23:03:12 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van de Windows-test-VM met de netwerkadapter op het geïsoleerde LAB LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `ad4a54c7da1f5338aacef378a1112d53df8da052eb9924df2b09eb89d3a1e1cd`

![M04-20261120-043 | CONFIG](<43-230312-M04-C2.png>)

---

### M04-20261120-044 | 2026-11-20 · CONFIG

**Onderwerp:** `44-230949-M04-C2.png`  
**Tijd en test-ID:** 23:09:49 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van pfSense met adapter 3 op het geïsoleerde LAB LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5f039f5e22d2ac638a287c64b1c2aca5f3fc68529388cf9d9772c410f1845f1a`

![M04-20261120-044 | CONFIG](<44-230949-M04-C2.png>)

---

### M04-20261120-045 | 2026-11-20 · CONFIG

**Onderwerp:** `45-231003-M04-C2.png`  
**Tijd en test-ID:** 23:10:03 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van pfSense met adapter 4 op het geïsoleerde OT LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `752e6af6da8c7cd6b52bb2055ec7c664ba3ea747e525b4cfe6acc46f9050c051`

![M04-20261120-045 | CONFIG](<45-231003-M04-C2.png>)

---

### M04-20261120-046 | 2026-11-20 · CONFIG

**Onderwerp:** `46-231221-M04-C2.png`  
**Tijd en test-ID:** 23:12:21 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense WAN-regeloverzicht met bogon-blokkade en het overzicht van gebruikersregels.  
**Bewijsgrens:** Configuratiereview van de WAN-zijde; een veilige live WAN→OT-proef blijft open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `901833b878009ecab0d16d3e89f412e1f6cc2518dd08092c9ffc2b2c5e1eb727`

![M04-20261120-046 | CONFIG](<46-231221-M04-C2.png>)

---

### M04-20261120-047 | 2026-11-20 · CONFIG

**Onderwerp:** `47-231638-M04-C2.png`  
**Tijd en test-ID:** 23:16:38 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense IPv4-portforwards vanaf MGMT naar de webinterfaces van FUXA01 en PLC01.  
**Bewijsgrens:** Configuratie van de bronbeperkte beheerforwards; geen end-to-end test en geen authenticatie- of TLS-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `fecad9bfdd65bb553f4e860e339aab9a25b403e8dbc08e0bc38555befb6ec91f`

![M04-20261120-047 | CONFIG](<47-231638-M04-C2.png>)

---

### M04-20261120-048 | 2026-11-20 · CONFIG

**Onderwerp:** `48-232137-M04-C2.png`  
**Tijd en test-ID:** 23:21:37 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense LAN-regeloverzicht met expliciete MGMT-toegang, OT-blokkade en LAN-defaultregels.  
**Bewijsgrens:** Configuratiebewijs van de regelvolgorde. De brede LAN IPv4-/IPv6-allows blijven onder review; geen bewezen end-to-end blokkade.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `aafe63cc48abc2351f3185d60cd8c1a3ed4207242aa8ddb7c8b3ce1f6f4d7566`

![M04-20261120-048 | CONFIG](<48-232137-M04-C2.png>)

---

### M04-20261120-049 | 2026-11-20 · CONFIG

**Onderwerp:** `49-232226-M04-C2.png`  
**Tijd en test-ID:** 23:22:26 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense NAT-overzicht met MGMT-portforwards voor FUXA01 en PLC01.  
**Bewijsgrens:** Configuratie van de bronbeperkte beheerforwards; geen end-to-end test.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `a959d52979277ee6e1803bef765fddd635530eb750f4ea4e2a136b8c06631d91`

![M04-20261120-049 | CONFIG](<49-232226-M04-C2.png>)

---

### M04-20261120-050 | 2026-11-20 · CONFIG

**Onderwerp:** `50-232340-M04-C2.png`  
**Tijd en test-ID:** 23:23:40 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense IPv4- en IPv6-routetabellen.  
**Bewijsgrens:** Routetabel als configuratiecontext; geen verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `59f295154247ab149955eac794660837f4b89bdcf47b1f0c8f3246b8c9e32d2b`

![M04-20261120-050 | CONFIG](<50-232340-M04-C2.png>)

---

### M04-20261120-051 | 2026-11-20 · CONFIG

**Onderwerp:** `51-232554-M04-C2.png`  
**Tijd en test-ID:** 23:25:54 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense IP-aliasoverzicht met de RFC1918-netwerkgroep.  
**Bewijsgrens:** Aliasobject als configuratiecontext; zegt niets over matchend verkeer.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5a279c97b3ee5f966d1537493710ca73a4091c80bae3fdc2c23dd7124f1b4029`

![M04-20261120-051 | CONFIG](<51-232554-M04-C2.png>)

---

### M04-20261120-052 | 2026-11-20 · CONFIG

**Onderwerp:** `52-232729-M04-C2.png`  
**Tijd en test-ID:** 23:27:29 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense-editor voor de IPv4-regel M04 LAN → OT default deny.  
**Bewijsgrens:** Regeldefinitie; op zichzelf geen bewijs van matchend verkeer.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5a33a314e524ef16ab1672bab017d939da34b2e2aa69f62fc20cd399122e1a7f`

![M04-20261120-052 | CONFIG](<52-232729-M04-C2.png>)
