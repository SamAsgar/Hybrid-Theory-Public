# M04 fase 21 — CORE C2 firewall- en isolatietests (20 november 2026)

Synthetische adressen staan alleen in deze tekst, naast de officiële alias. De beelden tonen aliaslabels of maskers ([adresplan](../../../../Architectuur/README.md#12-synthetisch-adresplan-sna)).

**51 gepubliceerde contextweergaven (CONTEXT EVIDENCE)** (52 geregistreerd; één dubbeling is op 3 december 2026 uit publicatie gehaald) · PRIVATE originelen niet opgenomen · **M04-CORE: IN PROGRESS**  
**Status:** F09–F12 en F16–F19 **TESTED / scoped PASS**; F13–F15 **PENDING / DESIGN-CONFIRM**; F20/F21 **DESIGN-CONFIRM**; F22/F23 **NO-ROUTE-VERIFIED**; F24 **CONFIG REVIEWED / SAFE LIVE TEST PENDING**; integrale AC04/AC07-matrix **PENDING**.

[Terug naar M04](../../README.md) · [Fasenoverzicht](../README.md) · [Galerij per fase](../../M04-GALERIJ.md) · [Saneringsrapport](M04-PHASE21-SANITIZATION-REPORT.md) · [Bewijsmanifest](M04-EVIDENCE-PHASE21.csv) · [SHA-256](SHA256SUMS.txt)

## Saneringsmethode en bewijsgrenzen

De openbare PNG's zijn afgeleiden van de private originelen. Geselecteerde woordfragmenten zijn overgenomen; de rest is opnieuw gezet met gecontroleerde technische termen, *officiële aliassen uit de private SSOT* of neutrale maskers. IPv4-, IPv6- en MAC-adressen, gebruikersnamen, machine- en segmentnamen, lokale paden en browsercontext zijn afgeschermd. De privéwaarden en koppeltabel worden niet gepubliceerd. Elk beeld is gemarkeerd als **Gesaneerde weergave**; kolommen kunnen daardoor verspringen en technische nevencontext kan ontbreken.

**Bewijsklasse: CONTEXT EVIDENCE.** Deze 51 beelden zijn gereconstrueerde tekstweergaven van private originelen, geen authentieke screenshots. Onderaan elk beeld staat daarom het label *CONTEXT EVIDENCE*, en niet *SANITIZED EVIDENCE* zoals bij de gesaneerde screenshots in de andere fasen. De weergaven gelden uitsluitend als contextbewijs. De vermelde teststatussen zijn ongewijzigd overgenomen uit de testregistratie en het [C2-projectlog](../../../../Projectlogboeken/2026-11-20-m04-core-c2-netwerkvalidatie.md); ze berusten niet op deze weergaven alleen.

De opnamen staan chronologisch op tijd (CET). Voor Windows-opnamen komt de tijd uit de oorspronkelijke bestandsnaam; voor de overige opnamen is de bijlagetijd een indicatie en kan de werkelijke opname eerder liggen. Tijden die in een log of terminal zichtbaar zijn, horen bij de getoonde gebeurtenis. Test-ID's staan alleen waar de koppeling bevestigd is. Twee bronopnamen zijn byte-identiek (M04-20261120-015 en -016); beide afgeleiden zijn behouden en de hashes gelden voor de openbare afgeleiden.

Een screenshot, een firewallregel en een connectiviteitstime-out zijn ieder afzonderlijk beperkt bewijs. Configuratiebeelden gelden als contextbewijs. De onderliggende originelen blijven in Private; publicatie is geen onafhankelijke audit of integrale missie-PASS. [C2-projectlog](../../../../Projectlogboeken/2026-11-20-m04-core-c2-netwerkvalidatie.md)

## Bewijsreeks

---

### M04-20261120-001 | 2026-11-20 · LOG

**Onderwerp:** `01-202142-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 20:21:42 CET (bestandsnaam) · —  
**Beschrijving:** pfSense LAN-log met expliciete MGMT-regel voor PLC01/OpenPLC op TCP/8080.  
**Bewijsgrens:** Logweergave van de toegestane beheerregel. TCP-bereikbaarheid is geen authenticatie- of TLS-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `8cd5ac20d86ec454bf1504a3f1a9161e239b1efa6957cc476f32dc45391e9fe2`

![M04-20261120-001 | LOG](<01-202142-M04-C2.png>)

---

### M04-20261120-002 | 2026-11-20 · LOG

**Onderwerp:** `02-202155-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 20:21:55 CET (bestandsnaam) · F10  
**Beschrijving:** pfSense LAB-log gefilterd op TCP/22 naar PLC01.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F10 **TESTED / scoped PASS**. LAB-bronbinding op leaseniveau en integrale AC04/AC07 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4c9d019afa89637bd065aa75835c9a59f5b38a548f0f91b8d14d3d5b8c38b29d`

![M04-20261120-002 | LOG](<02-202155-M04-C2.png>)

---

### M04-20261120-003 | 2026-11-20 · LOG

**Onderwerp:** `03-202211-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 20:22:11 CET (bestandsnaam) · F11  
**Beschrijving:** pfSense LAB-log gefilterd op TCP/44818 naar PLC01.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F11 **TESTED / scoped PASS**. Geen listenerbewijs voor TCP/44818; integrale AC04/AC07 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d03237f4980c4b33e262cfe71f25c9bca712d7afb5c7dc1015c89efc4961934b`

![M04-20261120-003 | LOG](<03-202211-M04-C2.png>)

---

### M04-20261120-004 | 2026-11-20 · LOG

**Onderwerp:** `04-202252-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 20:22:52 CET (bestandsnaam) · F12  
**Beschrijving:** pfSense LAB-log gefilterd op ICMP naar PLC01. De weergave bevat ook oudere logregels.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F12 **TESTED / scoped PASS**. Oudere logregels in beeld tellen niet als nieuwe waarneming.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d341fa6c226aa59732de98a81450ace8ecda8423352da7b038c0c4e9f6d25f56`

![M04-20261120-004 | LOG](<04-202252-M04-C2.png>)

---

### M04-20261120-005 | 2026-11-20 · LOG

**Onderwerp:** `05-203056-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 20:30:56 CET (bijlagetijd, indicatie) · F09  
**Beschrijving:** pfSense LAB-log gefilterd op TCP/8080 naar PLC01.  
**Bewijsgrens:** Gelogde BLOCK voor het getoonde LAB→PLC01-pakket: F09 **TESTED / scoped PASS**. LAB-bronbinding op leaseniveau en integrale AC04/AC07 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c5f034b358c9564bc0d2ac2fdb4cccb375d7668a7f00a103ec34e81485a01153`

![M04-20261120-005 | LOG](<05-203056-M04-C2.png>)

---

### M04-20261120-006 | 2026-11-20 · CONFIG

**Onderwerp:** `06-205657-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 20:56:57 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense LAN-regels voor MGMT-toegang tot FUXA01 en PLC01 en de standaardblokkade richting OT.  
**Bewijsgrens:** Configuratiebewijs van de regelvolgorde; geen bewezen end-to-end blokkade.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `8466665da84fd8155e3a1743525a8caba61ef79b299278ade42af3c321fdbe3b`

![M04-20261120-006 | CONFIG](<06-205657-M04-C2.png>)

---

### M04-20261120-007 | 2026-11-20 · TEST

**Onderwerp:** `07-210015-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:00:15 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met routeringsonderzoek naar een OT-adres.  
**Bewijsgrens:** De directe route naar OT koos de fysieke uplink, niet het beheerpad. Ondersteunt dat F13–F15 **PENDING / DESIGN-CONFIRM** blijven.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `223122ce5ae011f8273105dfd22116794f1f92dd05bca48faf1cc404e7e33aa2`

![M04-20261120-007 | TEST](<07-210015-M04-C2.png>)

---

### M04-20261120-008 | 2026-11-20 · CONFIG

**Onderwerp:** `08-210144-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:01:44 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met adapterstatus, IPv4-adressen en VMnet1-routegegevens.  
**Bewijsgrens:** Momentopname van hostadapters en routes; geen test van een verkeersstroom.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `b6352cba295d411ab7da31e00fca6e8af51f712e501361560ac3cbb7b350a27b`

![M04-20261120-008 | CONFIG](<08-210144-M04-C2.png>)

---

### M04-20261120-009 | 2026-11-20 · CONFIG

**Onderwerp:** `09-210341-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:03:41 CET (bestandsnaam) · —  
**Beschrijving:** Lenovo PowerShell met netwerkadapters, IPv4-adressen en routetabel.  
**Bewijsgrens:** Momentopname van hostadapters en routes; geen test van een verkeersstroom.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d55096bf2fa126b351510ba78e4fe49b55453f76f02a4b5fe08b360c06ee06ed`

![M04-20261120-009 | CONFIG](<09-210341-M04-C2.png>)

---

### M04-20261120-010 | 2026-11-20 · TEST

**Onderwerp:** `10-210425-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:04:25 CET (bestandsnaam) · —  
**Beschrijving:** Lenovo PowerShell met VMnet1-routering en HTTPS-probe naar pfSense op TCP/443.  
**Bewijsgrens:** Firewallbeheer bereikbaar via het host-only segment; geen authenticatie- of TLS-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2af767d870e3faa19c00e85a6a34f71c015b9fc0f6aaaee9d0b074ac35500fe4`

![M04-20261120-010 | TEST](<10-210425-M04-C2.png>)

---

### M04-20261120-011 | 2026-11-20 · TEST

**Onderwerp:** `11-210949-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:09:49 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met HTTPS-probe en begin van de poortcontroles richting pfSense.  
**Bewijsgrens:** De probes hebben het firewalladres als bestemming, niet PLC01; geen bewijs voor F13–F15.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `e74362bfdd53fa68b0488662916a3534911db491bd8da81993a2fead1881b028`

![M04-20261120-011 | TEST](<11-210949-M04-C2.png>)

---

### M04-20261120-012 | 2026-11-20 · TEST

**Onderwerp:** `12-211033-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:10:33 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell met controles richting pfSense op TCP/502, TCP/22 en TCP/44818.  
**Bewijsgrens:** Negatieve probes naar het firewalladres toetsen een andere bestemming dan PLC01. F13–F15 blijven **PENDING / DESIGN-CONFIRM**.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `55c1ed28e61ea5a0f84f255f5aa54bb24196bfbde97fabf59ca193f8756f0b0c`

![M04-20261120-012 | TEST](<12-211033-M04-C2.png>)

---

### M04-20261120-013 | 2026-11-20 · TROUBLESHOOT

**Onderwerp:** `13-211736-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:17:36 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met route naar MGMT en eerste TCP/8080-poging met shelltypefout.  
**Bewijsgrens:** Shelltypefout; deze poging telt niet mee als testresultaat.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c331cef726b1cf0b0896ed9e84d43565819dc5b129a29c61c8580a1b177dbc51`

![M04-20261120-013 | TROUBLESHOOT](<13-211736-M04-C2.png>)

---

### M04-20261120-014 | 2026-11-20 · TEST

**Onderwerp:** `14-212139-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:21:39 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** Lenovo PowerShell vergelijkt directe TCP/8080-toegang tot PLC01 met toegang via het pfSense-portforward.  
**Bewijsgrens:** De directe TCP/8080-poging naar `PLC01_OT_IP` (synthetisch `10.84.70.13`) mislukt; via het host-only segment en de bronbeperkte beheerforward slaagt TCP/8080. Geen authenticatie- of TLS-PASS; F13–F15 open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c35c144afb6d9f08ab3a3cb329b810ed0f5d2286a14be777a90f3e28600040dd`

![M04-20261120-014 | TEST](<14-212139-M04-C2.png>)

---

### M04-20261120-015 | 2026-11-20 · CONFIG

**Onderwerp:** `15-212349-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:23:49 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** OpenPLC-dashboard van de M04-motorsimulatie met runtimelog en luisterpoorten.  
**Bewijsgrens:** Runtimecontext, geen netwerktest. De bronopname is byte-identiek aan die van M04-20261120-016; geen afzonderlijke waarneming.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `3787739bc53ffc76160b7b89892cab6692fac422931b3346d4c489d069be6eb2`

![M04-20261120-015 | CONFIG](<15-212349-M04-C2.png>)

---

### M04-20261120-016 | 2026-11-20 · CONFIG

**Onderwerp:** `16-212529-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Publicatie:** beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan 15-212349-M04-C2.png; het origineel blijft privé bewaard)  
**Tijd en test-ID:** 21:25:29 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** OpenPLC-dashboard van de M04-motorsimulatie met runtimelog en luisterpoorten.  
**Bewijsgrens:** Runtimecontext, geen netwerktest. De bronopname is byte-identiek aan die van M04-20261120-015; geen afzonderlijke waarneming.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** vervallen

*Beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan 15-212349-M04-C2.png; het origineel blijft privé bewaard).*

---

### M04-20261120-017 | 2026-11-20 · TEST

**Onderwerp:** `17-213639-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:36:39 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met herhaalde route- en TCP/8080-probes richting MGMT.  
**Bewijsgrens:** Een time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-020) ondersteunt dit F16.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `723ed850536d011dabf072251b5bae4c627a19e64f54945b9735bb743a35b7dd`

![M04-20261120-017 | TEST](<17-213639-M04-C2.png>)

---

### M04-20261120-018 | 2026-11-20 · TEST

**Onderwerp:** `18-213923-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:39:23 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met TCP/8080-probe richting MGMT en zichtbare exitcode.  
**Bewijsgrens:** Een time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-020) ondersteunt dit F16.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `692784a91eb0dfa5b5fde83167056556f825778a317f0ca92388f846c3632f40`

![M04-20261120-018 | TEST](<18-213923-M04-C2.png>)

---

### M04-20261120-019 | 2026-11-20 · TEST

**Onderwerp:** `19-214037-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:40:37 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** PLC01-terminal met herhaalde TCP/8080-probes richting MGMT en controle van de OpenPLC-service.  
**Bewijsgrens:** Een time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-020) ondersteunt dit F16.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `23e74efe79261958a52deca3ebea0e07319a6ad9fce5ae8f060460cd0c2c6ace`

![M04-20261120-019 | TEST](<19-214037-M04-C2.png>)

---

### M04-20261120-020 | 2026-11-20 · LOG

**Onderwerp:** `20-214259-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:42:59 CET (bijlagetijd, indicatie) · F16  
**Beschrijving:** pfSense OT-log gefilterd op TCP/8080 met standaardblokkades richting MGMT.  
**Bewijsgrens:** Gelogde default-deny op de OT-ingress voor de getoonde flow: F16 **TESTED / scoped PASS**. Geen volledige OT→MGMT-garantie.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `a825cc0154db23941a0544797301cbbd02e77eab3befb73bbd914f9f59fbad8f`

![M04-20261120-020 | LOG](<20-214259-M04-C2.png>)

---

### M04-20261120-021 | 2026-11-20 · TEST

**Onderwerp:** `21-215540-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 21:55:40 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** FUXA01-terminal met routecontrole ter voorbereiding op de TCP/443-probe richting MGMT.  
**Bewijsgrens:** Voorbereidende routecontrole; geen testresultaat.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c4edb53eeae3fe840c3a1763b753cfd48808d3230a847fe64c259adb0b994ef0`

![M04-20261120-021 | TEST](<21-215540-M04-C2.png>)

---

### M04-20261120-022 | 2026-11-20 · LOG

**Onderwerp:** `22-220225-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:02:25 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** pfSense OT-logfilter voor TCP/443 met nul overeenkomende regels in deze opname.  
**Bewijsgrens:** Nul overeenkomende regels in deze opname; op zichzelf geen blokkadebewijs.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `9083307b8aa56fcc6dc175470d2f3c25c487afe6367a053d69acbe7082eba804`

![M04-20261120-022 | LOG](<22-220225-M04-C2.png>)

---

### M04-20261120-023 | 2026-11-20 · TROUBLESHOOT

**Onderwerp:** `23-220340-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:03:40 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** FUXA01-terminal met route en eerste TCP/443-pogingen met shellsyntaxisfout.  
**Bewijsgrens:** Shellsyntaxisfout; deze pogingen tellen niet mee. F17 gebruikt de daaropvolgende geldige HTTPS-probe (M04-20261120-024).  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `9575795b5a5bce9b88db02569f1ef9b63639b1ec7346f354d94eef5490cfedb1`

![M04-20261120-023 | TROUBLESHOOT](<23-220340-M04-C2.png>)

---

### M04-20261120-024 | 2026-11-20 · TEST

**Onderwerp:** `24-220515-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:05:15 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** FUXA01-terminal met HTTPS-probe richting pfSense MGMT op TCP/443 en de weergegeven time-out.  
**Bewijsgrens:** Time-out van de geldige HTTPS-probe. Samen met de OT-log (M04-20261120-025) ondersteunt dit F17; het beheerbeleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `a1d3b9c2c4f53b85220a0d01493706bfd10d30fe1efe85e216edcbd57f91b059`

![M04-20261120-024 | TEST](<24-220515-M04-C2.png>)

---

### M04-20261120-025 | 2026-11-20 · LOG

**Onderwerp:** `25-220617-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:06:17 CET (bijlagetijd, indicatie) · F17  
**Beschrijving:** pfSense OT-log met TCP/443-regels voor de FUXA01-probe richting pfSense MGMT.  
**Bewijsgrens:** Gelogde BLOCK voor de getoonde flow: F17 **TESTED / scoped PASS**. Het beheerbeleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d69dc6ff359da97732712f0328f17d507d2efb259f1dbd4a3ee549329dd74481`

![M04-20261120-025 | LOG](<25-220617-M04-C2.png>)

---

### M04-20261120-026 | 2026-11-20 · TEST

**Onderwerp:** `26-220814-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:08:14 CET (bijlagetijd, indicatie) · F18  
**Beschrijving:** PLC01-terminal met TCP/22-probe richting pfSense OT en de weergegeven time-out.  
**Bewijsgrens:** Time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-027) ondersteunt dit F18; het SSH-beleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `71a3add19e273f2b5af4d115d691d2a5cdc494b778588b2642576effc2c63080`

![M04-20261120-026 | TEST](<26-220814-M04-C2.png>)

---

### M04-20261120-027 | 2026-11-20 · LOG

**Onderwerp:** `27-220959-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:09:59 CET (bijlagetijd, indicatie) · F18  
**Beschrijving:** pfSense OT-log met TCP/22-regels voor de PLC01-probe richting pfSense OT.  
**Bewijsgrens:** Gelogde BLOCK voor de getoonde flow: F18 **TESTED / scoped PASS**. Het SSH-beleid voor pfSense staat ter eigenaarreview.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `bf2bfe064787f4452fa6df5e037ca42e153b83f6b05f182f8af134a76224ccd7`

![M04-20261120-027 | LOG](<27-220959-M04-C2.png>)

---

### M04-20261120-028 | 2026-11-20 · TEST

**Onderwerp:** `28-221211-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:12:11 CET (bijlagetijd, indicatie) · F19  
**Beschrijving:** PLC01-terminal met HTTP-probe naar een externe bestemming op TCP/80.  
**Bewijsgrens:** Time-out alleen is geen blokkadebewijs. Samen met de OT-log (M04-20261120-029) ondersteunt dit F19.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `6237c14bf3129edf6f10fdeb66ce3026cf0549be19440e4a5aa86985abc04b4b`

![M04-20261120-028 | TEST](<28-221211-M04-C2.png>)

---

### M04-20261120-029 | 2026-11-20 · LOG

**Onderwerp:** `29-221308-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:13:08 CET (bijlagetijd, indicatie) · F19  
**Beschrijving:** pfSense OT-log met TCP/80-regels bij de externe HTTP-probe.  
**Bewijsgrens:** Gelogde BLOCK voor de getoonde bestemming: F19 **TESTED / scoped PASS**. Geen garantie voor andere bestemmingen of protocollen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `a6d35de65d19f0fd28c52b305e9939b37cb328a3cecf26c454cd320eea9aa370`

![M04-20261120-029 | LOG](<29-221308-M04-C2.png>)

---

### M04-20261120-030 | 2026-11-20 · TEST

**Onderwerp:** `30-221528-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:15:28 CET (bijlagetijd, indicatie) · F20  
**Beschrijving:** PLC01-terminal met externe DNS-query op UDP/53 en de weergegeven time-out.  
**Bewijsgrens:** DNS-time-out in de getoonde proef. De goedgekeurde resolver is een ontwerpbesluit: F20 **DESIGN-CONFIRM**.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `3b8a119dbce76f82ae7fc44b42b13ba6faa225d5837ace43cb59830a770d7147`

![M04-20261120-030 | TEST](<30-221528-M04-C2.png>)

---

### M04-20261120-031 | 2026-11-20 · LOG

**Onderwerp:** `31-221808-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:18:08 CET (bijlagetijd, indicatie) · F20  
**Beschrijving:** pfSense OT-log met de UDP/53-regel bij de externe DNS-query.  
**Bewijsgrens:** BLOCK waargenomen voor de getoonde DNS-query. F20 blijft **DESIGN-CONFIRM**: het toegestane DNS-ontwerp is nog niet vastgesteld.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `90c8cc9468d50442bb01aa1958e152bb7a35e638665cf055253e6b02adfc1b33`

![M04-20261120-031 | LOG](<31-221808-M04-C2.png>)

---

### M04-20261120-032 | 2026-11-20 · TEST

**Onderwerp:** `32-222911-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:29:11 CET (bijlagetijd, indicatie) · F21  
**Beschrijving:** FUXA01-terminal met routecontrole en probe naar een externe NTP-bestemming op UDP/123.  
**Bewijsgrens:** UDP kent geen verbindingshandshake; een netcat-succesmelding zonder NTP-antwoord bewijst geen bereikbaarheid. F21 **DESIGN-CONFIRM**.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `eb55966876a27b255224355f2222ae3b761a78dcf9d5d8e198494637130add8e`

![M04-20261120-032 | TEST](<32-222911-M04-C2.png>)

---

### M04-20261120-033 | 2026-11-20 · LOG

**Onderwerp:** `33-223646-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:36:46 CET (bijlagetijd, indicatie) · F21  
**Beschrijving:** pfSense OT-log met UDP/123-regels bij de externe NTP-probe.  
**Bewijsgrens:** BLOCK waargenomen voor de getoonde NTP-probe. F21 blijft **DESIGN-CONFIRM**: de goedgekeurde tijdbron is nog niet vastgesteld.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `530b344bc00f0429c1cd9f9cebac65a5b78bc9da4b29bb20f49195377d9217d2`

![M04-20261120-033 | LOG](<33-223646-M04-C2.png>)

---

### M04-20261120-034 | 2026-11-20 · CONFIG

**Onderwerp:** `34-224123-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:41:23 CET (bijlagetijd, indicatie) · F23  
**Beschrijving:** FUXA01-terminal met IPv6-adressen en routes op de interfaces. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `931d3d6d5b8ec7f227d1271618b1a6f8f1580f3cd9320d0d0c89a0dd5fb051df`

![M04-20261120-034 | CONFIG](<34-224123-M04-C2.png>)

---

### M04-20261120-035 | 2026-11-20 · CONFIG

**Onderwerp:** `35-224141-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:41:41 CET (bijlagetijd, indicatie) · F22  
**Beschrijving:** PLC01-terminal met IPv6-adressen en routes op de OT-interface. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `60858b4d60030ecd07336e20ab5ee24fe225b8680ad621d9b163c653908a066c`

![M04-20261120-035 | CONFIG](<35-224141-M04-C2.png>)

---

### M04-20261120-036 | 2026-11-20 · CONFIG

**Onderwerp:** `36-224331-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:43:31 CET (bijlagetijd, indicatie) · F22, F23  
**Beschrijving:** pfSense-interfaceoverzicht met IPv6-link-local-adressen. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4d5868f8f5d2526730490aa360500254ffd88ea76861044f4f2a21191e326147`

![M04-20261120-036 | CONFIG](<36-224331-M04-C2.png>)

---

### M04-20261120-037 | 2026-11-20 · CONFIG

**Onderwerp:** `37-224748-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:47:48 CET (bijlagetijd, indicatie) · F23  
**Beschrijving:** Lenovo PowerShell met IPv6-adressen en IPv6-routes voor VMware- en hostinterfaces. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `21a9be292a138eb8acdc0ad23abfa25cf296f47c7fefec58ad8cb86a44bd6202`

![M04-20261120-037 | CONFIG](<37-224748-M04-C2.png>)

---

### M04-20261120-038 | 2026-11-20 · CONFIG

**Onderwerp:** `38-225013-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:50:13 CET (bijlagetijd, indicatie) · F23  
**Beschrijving:** Lenovo PowerShell met IPv6-routes en een gerichte controle op de IPv6-default route. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `0f88580b5a89b15837ab5c66115251a66c506ae6837d99d59e8e60c6fec0d8a6`

![M04-20261120-038 | CONFIG](<38-225013-M04-C2.png>)

---

### M04-20261120-039 | 2026-11-20 · CONFIG

**Onderwerp:** `39-225428-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:54:28 CET (bijlagetijd, indicatie) · F22  
**Beschrijving:** CLIENT01 PowerShell met inventarisatie van IPv6-adressen en routes. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `62808c031645ef8af0a12eefc5cb87f95766181d72d49aed38cb979029777665`

![M04-20261120-039 | CONFIG](<39-225428-M04-C2.png>)

---

### M04-20261120-040 | 2026-11-20 · CONFIG

**Onderwerp:** `40-225624-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 22:56:24 CET (bijlagetijd, indicatie) · F22  
**Beschrijving:** CLIENT01 PowerShell met IPv6-routegegevens en controle van de default gateway. Ondersteunende configuratiecontrole.  
**Bewijsgrens:** Ondersteunt **NO-ROUTE-VERIFIED** binnen de geïnspecteerde topologie; geen IPv6-firewall-PASS. De brede LAN IPv6-allow en alternatieve paden blijven onder review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4d88d3ace79f936a6adc1bfefe2ad09f1ea05c84ef9bb91409cacc66020e7f5c`

![M04-20261120-040 | CONFIG](<40-225624-M04-C2.png>)

---

### M04-20261120-041 | 2026-11-20 · CONFIG

**Onderwerp:** `41-230005-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:00:05 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van een OT-VM met de netwerkadapter op het geïsoleerde OT LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `edb78d23d301a8104aa7cedfcc16fb6a10dc282734ec9d50015d2ba5c6db1a9e`

![M04-20261120-041 | CONFIG](<41-230005-M04-C2.png>)

---

### M04-20261120-042 | 2026-11-20 · CONFIG

**Onderwerp:** `42-230206-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:02:06 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van een OT-VM met de netwerkadapter op het geïsoleerde OT LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `eeec8beca3390b5a6f6c83505b2b5c8e760c42b568bbb8daf2b61b14e4ccd843`

![M04-20261120-042 | CONFIG](<42-230206-M04-C2.png>)

---

### M04-20261120-043 | 2026-11-20 · CONFIG

**Onderwerp:** `43-230312-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:03:12 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van de Windows-test-VM met de netwerkadapter op het geïsoleerde LAB LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c28db317720f7864584b4b923771ab8c98bc29a76b3e1191aa21c04e494796aa`

![M04-20261120-043 | CONFIG](<43-230312-M04-C2.png>)

---

### M04-20261120-044 | 2026-11-20 · CONFIG

**Onderwerp:** `44-230949-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:09:49 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van pfSense met adapter 3 op het geïsoleerde LAB LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `131fc4be056ef0dfcf96113698b80eb8b5fa632e8d349e5b9346e85cafe4cc88`

![M04-20261120-044 | CONFIG](<44-230949-M04-C2.png>)

---

### M04-20261120-045 | 2026-11-20 · CONFIG

**Onderwerp:** `45-231003-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:10:03 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** VMware-instellingen van pfSense met adapter 4 op het geïsoleerde OT LAN Segment.  
**Bewijsgrens:** Adaptertoewijzing in VMware; ondersteunt gescheiden L2-segmenten, maar is geen firewall- of verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `824cdc87f840563fe5b57e089adfb35fa7c8852527eeff0f612a6160d19bb2a8`

![M04-20261120-045 | CONFIG](<45-231003-M04-C2.png>)

---

### M04-20261120-046 | 2026-11-20 · CONFIG

**Onderwerp:** `46-231221-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:12:21 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense WAN-regeloverzicht met bogon-blokkade en het overzicht van gebruikersregels.  
**Bewijsgrens:** Configuratiereview van de WAN-zijde; een veilige live WAN→OT-proef blijft open.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `8a5eb641fb8a68b0bc7e1184aa22021b6f5169b2daeee58c96c912f3e817b052`

![M04-20261120-046 | CONFIG](<46-231221-M04-C2.png>)

---

### M04-20261120-047 | 2026-11-20 · CONFIG

**Onderwerp:** `47-231638-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:16:38 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense IPv4-portforwards vanaf MGMT naar de webinterfaces van FUXA01 en PLC01.  
**Bewijsgrens:** Configuratie van de bronbeperkte beheerforwards; geen end-to-end test en geen authenticatie- of TLS-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2349eeb017d86fa846d09e2cb9ecc22fc6822fd837e66e7adb6d60c1b2dfe74a`

![M04-20261120-047 | CONFIG](<47-231638-M04-C2.png>)

---

### M04-20261120-048 | 2026-11-20 · CONFIG

**Onderwerp:** `48-232137-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:21:37 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense LAN-regeloverzicht met expliciete MGMT-toegang, OT-blokkade en LAN-defaultregels.  
**Bewijsgrens:** Configuratiebewijs van de regelvolgorde. De brede LAN IPv4-/IPv6-allows blijven onder review; geen bewezen end-to-end blokkade.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `ef75eb3fd317926c78bdba8783fe763b9ed1e6bffda657031fd1f88f933acaa2`

![M04-20261120-048 | CONFIG](<48-232137-M04-C2.png>)

---

### M04-20261120-049 | 2026-11-20 · CONFIG

**Onderwerp:** `49-232226-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:22:26 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense NAT-overzicht met MGMT-portforwards voor FUXA01 en PLC01.  
**Bewijsgrens:** Configuratie van de bronbeperkte beheerforwards; geen end-to-end test.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4af23e66032d02d17e0c7bb5e72a1fbd3f012a83402172c3fa9019670ac53281`

![M04-20261120-049 | CONFIG](<49-232226-M04-C2.png>)

---

### M04-20261120-050 | 2026-11-20 · CONFIG

**Onderwerp:** `50-232340-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:23:40 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense IPv4- en IPv6-routetabellen.  
**Bewijsgrens:** Routetabel als configuratiecontext; geen verkeerstest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `f4416ac493d160a21e6b685aa7485abcade6c191bf841c6bb7ff8c2bf6fd3fa4`

![M04-20261120-050 | CONFIG](<50-232340-M04-C2.png>)

---

### M04-20261120-051 | 2026-11-20 · CONFIG

**Onderwerp:** `51-232554-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:25:54 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense IP-aliasoverzicht met de RFC1918-netwerkgroep.  
**Bewijsgrens:** Aliasobject als configuratiecontext; zegt niets over matchend verkeer.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `6847872e20d51d0212f0c8bf240b418abfd70db3d4591431bd8f7b24c39d0de6`

![M04-20261120-051 | CONFIG](<51-232554-M04-C2.png>)

---

### M04-20261120-052 | 2026-11-20 · CONFIG

**Onderwerp:** `52-232729-M04-C2.png`  
**Bewijsklasse:** CONTEXT EVIDENCE (gereconstrueerde weergave, geen authentieke screenshot)  
**Tijd en test-ID:** 23:27:29 CET (bijlagetijd, indicatie) · —  
**Beschrijving:** pfSense-editor voor de IPv4-regel M04 LAN → OT default deny.  
**Bewijsgrens:** Regeldefinitie; op zichzelf geen bewijs van matchend verkeer.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `b2a912ce180803fac4be40ecc9a90d9170a5ec5e58c00297e133c82e55853ce2`

![M04-20261120-052 | CONFIG](<52-232729-M04-C2.png>)
