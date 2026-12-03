# M04 fase 20 — OT-segmentatie en regressietests (19 november 2026)

**53 gepubliceerde gesaneerde screenshots** (55 geregistreerd; twee byte-identieke dubbelingen zijn op 3 december 2026 uit publicatie gehaald) · PRIVATE originelen niet opgenomen · **M04-CORE: IN PROGRESS**  
**Status:** AC01–AC03 functionele deeltests binnen gerapporteerde scope; integrale AC04/AC07-matrix **PENDING**.

[Terug naar M04](../../README.md) · [Galerij per fase](../../M04-GALERIJ.md) · [Saneringsrapport](M04-PHASE20-SANITIZATION-REPORT.md)

## Saneringsmethode en bewijsgrenzen

Echte IP-adressen, MAC-adressen en identificerende gebruikers-/hostgegevens zijn onomkeerbaar vervangen door *officiële aliassen uit de private SSOT* of, waar geen gevalideerde mapping bestaat, `REDACTED_*`. De privéwaarden en koppeltabel worden niet gepubliceerd. Overige configuratie, testuitvoer en firewallacties blijven zoveel mogelijk leesbaar. Alle screenshots zijn nieuwe publieke RGB-PNG-bestanden zonder metadata.

Een screenshot, een firewallregel en een connectiviteitstimeout zijn ieder afzonderlijk beperkt bewijs. De onderliggende originelen blijven in Private; publicatie is geen onafhankelijke audit of integrale missie-PASS.

## Bewijsreeks

---

### M04-20261119-001 | 2026-11-19 · LOG

**Onderwerp:** `Screenshot 2026-11-19 205046.png`  
**Beschrijving:** pfSense-firewalllog filtert LAB→PLC01-verkeer en toont geblokkeerde TCP/502-pogingen na een regelwijziging.  
**Bewijsgrens:** Beperkt bewijs van een deny op dit bron-doelpaar; geen volledige AC04-acceptatie.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `559a3e2139716ee36bcb570d31ae45a703a8c1c6a86d87946fd1c95b19e4bdb2`

![M04-20261119-001 | LOG](<Screenshot 2026-11-19 205046.png>)

---

### M04-20261119-002 | 2026-11-19 · LOG

**Onderwerp:** `Screenshot 2026-11-19 205131.png`  
**Beschrijving:** pfSense-firewalllog filtert LAB→FUXA01-verkeer en toont geblokkeerde verbindingen na de wijziging.  
**Bewijsgrens:** Beperkt bewijs van blokkades op de getoonde verbindingen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `3a95eda50353f43169523a589d6f913a75396279f1daf429975a0fb199716a6c`

![M04-20261119-002 | LOG](<Screenshot 2026-11-19 205131.png>)

---

### M04-20261119-003 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-175850).png`  
**Beschrijving:** FUXA-verbindingsoverzicht toont de PLC01-motorverbinding met een gele statusindicator.  
**Bewijsgrens:** Beginsituatie; de betekenis van de status moet niet als succesvolle verbinding worden aangenomen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `451f9f155bfa01f38c299537d3e94f22b7aaf8bb47eb2ac274846b409cb39d0f`

![M04-20261119-003 | CONFIG](<image(20261119-175850).png>)

---

### M04-20261119-004 | 2026-11-19 · TROUBLESHOOT

**Onderwerp:** `image(20261119-180020).png`  
**Beschrijving:** FUXA-venster Connection Property toont Modbus TCP-instellingen en een rode indicator voor de PLC-verbinding.  
**Bewijsgrens:** Configuratie en verbindingsprobleem zichtbaar; geen PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `822bfd67465e8a709211126d0a5ac72ebc1cd52b05d73b1719c20a414e0de65c`

![M04-20261119-004 | TROUBLESHOOT](<image(20261119-180020).png>)

---

### M04-20261119-005 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-180132).png`  
**Beschrijving:** OpenPLC-webinterface toont de runtime in gestopte toestand.  
**Bewijsgrens:** Startstatus van de PLC, geen actief proces.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5cf6b27038cfe9f4dd23c639a7facdd47ed899a62c6c80f850930a1a77e2445b`

![M04-20261119-005 | CONFIG](<image(20261119-180132).png>)

---

### M04-20261119-006 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-180210).png`  
**Beschrijving:** OpenPLC-dashboard toont de runtime na starten met een draaiende status.  
**Bewijsgrens:** Runtime draait; HMI-verkeer is daarmee nog niet bewezen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `3cf242713d305007cd7b004fa5993b97bb97b31b1e548a9e8ea13cb858487432`

![M04-20261119-006 | CONFIG](<image(20261119-180210).png>)

---

### M04-20261119-007 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-180325).png`  
**Beschrijving:** FUXA toont de tags Motor_Start en Motor_Running met de op dat moment uitgelezen waarden.  
**Bewijsgrens:** Een tagoverzicht bewijst niet automatisch een succesvol schrijfactiepad.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d070081262e941b2d8b3ac630207e6ffb43be185f2c3f3655784313bc40cacbc`

![M04-20261119-007 | TEST](<image(20261119-180325).png>)

---

### M04-20261119-008 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-180434).png`  
**Beschrijving:** De FUXA-Home/Motor_Control-weergave is geopend.  
**Bewijsgrens:** Navigatie naar het motorscherm; geen functietest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `fd514e40df0e53459022c3d3ee4d5bcb1604f5b8a3d20dc56aab2731af06c798`

![M04-20261119-008 | CONFIG](<image(20261119-180434).png>)

---

### M04-20261119-009 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-180617).png`  
**Beschrijving:** FUXA-editor toont de MainView-ontwerpruimte.  
**Bewijsgrens:** Werkzaamheden aan HMI-visualisatie.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `30ca2e2f26748819e2700f2c3c2b64b7e3472a3ea7c5dbaa837854406aa9ae28`

![M04-20261119-009 | CONFIG](<image(20261119-180617).png>)

---

### M04-20261119-010 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-180732).png`  
**Beschrijving:** De Motor_Control-component is geselecteerd in de HMI-editor.  
**Bewijsgrens:** Selectie van een UI-element, geen ingestelde actie aangetoond.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c4b5c8ff693fe8e04a097b1e8326c2c42ae51aa581918ba3de3e83c7b44e2766`

![M04-20261119-010 | CONFIG](<image(20261119-180732).png>)

---

### M04-20261119-011 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-180835).png`  
**Beschrijving:** Eigenschappenpaneel toont de geselecteerde Motor_Control-component, inclusief naam en weergaveopties.  
**Bewijsgrens:** Alleen elementconfiguratie zichtbaar.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `9995799f475fb53e73a7044988d32ea05c53bfd92ac06bdaacbee6fbcada9b8b`

![M04-20261119-011 | CONFIG](<image(20261119-180835).png>)

---

### M04-20261119-012 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-181014).png`  
**Beschrijving:** FUXA Button Settings toont een toggle gekoppeld aan de Motor_Start-tag.  
**Bewijsgrens:** Schrijfbestemming geconfigureerd; geslaagde schrijfactie apart verifiëren.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `44614caf104ffa0bd4b6008d005c1669598bc341b75c9876819815a9a6a51129`

![M04-20261119-012 | CONFIG](<image(20261119-181014).png>)

---

### M04-20261119-013 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-181418).png`  
**Beschrijving:** OpenPLC Monitoring toont twee motorgerelateerde booleans op TRUE tijdens de draaitest.  
**Bewijsgrens:** Momentopname van PLC-variabelen; oorzaak van de waarde apart aantonen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c34baa101def17a49da51f22ee6d10a62e5839eb40a2b56f70f04d94f4f6357a`

![M04-20261119-013 | TEST](<image(20261119-181418).png>)

---

### M04-20261119-014 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-181447).png`  
**Beschrijving:** OpenPLC Monitoring toont dezelfde booleans weer op FALSE in de stoptoestand.  
**Bewijsgrens:** Momentopname van het stoppen van de motorsimulatie.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `80603e6bfa885c82c70dd93ea7b0372dcff6035dfdc776d52dc200f86d4475d3`

![M04-20261119-014 | TEST](<image(20261119-181447).png>)

---

### M04-20261119-015 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-181536).png`  
**Beschrijving:** FUXA leest Motor_Start en Motor_Running beide als 0 terug.  
**Bewijsgrens:** Beperkte leesbackcontrole; end-to-end schrijf- en netwerkpad niet volledig bewezen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `eb639f11273f401dc44816314c4fe312de6563b1b9377c567e78d4e3b27cbe01`

![M04-20261119-015 | TEST](<image(20261119-181536).png>)

---

### M04-20261119-016 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-181717).png`  
**Beschrijving:** pfSense toont bestaande LAN-firewallregels, waaronder toegang voor beheer en het OT-segment.  
**Bewijsgrens:** Regeloverzicht, geen bewijs dat elke regel correct wordt afgedwongen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `af767d2d5408aa69f4819c47b728c111f512ef474f3d879678520a372c17eb57`

![M04-20261119-016 | CONFIG](<image(20261119-181717).png>)

---

### M04-20261119-017 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-182004).png`  
**Beschrijving:** PowerShell op de Lenovo-beheerhost test TCP/502 naar PLC01 en meldt een mislukte verbinding.  
**Bewijsgrens:** Negatief testresultaat, maar de bronroute maakt de segmentatieclaim beperkt.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `65bacc1186869914635e5632c72b80f2301001964db4557cbc4c096adb034401`

![M04-20261119-017 | TEST](<image(20261119-182004).png>)

---

### M04-20261119-018 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-182328).png`  
**Beschrijving:** Een rechtstreeks vanaf de Wi-Fi-host uitgevoerde OT-verbindingspoging resulteert in een timeout.  
**Bewijsgrens:** Niet gebruiken als zelfstandig bewijs voor isolatie tussen de juiste firewallzones.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `04a0abc03277690e416afd973ceb98bc833742ca2f6a5a971e073afb277a5e84`

![M04-20261119-018 | TEST](<image(20261119-182328).png>)

---

### M04-20261119-019 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-183059).png`  
**Beschrijving:** PowerShell op CLIENT01 in LAB test Modbus TCP/502 richting PLC01 en krijgt geen verbinding.  
**Bewijsgrens:** Negatieve test vanaf relevante bronzone; correleren met pfSense-blocklog.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `ec38e44dabbe8a83ddc8c468fa729a3acb5f7e832621ad0cc525267236022ba8`

![M04-20261119-019 | TEST](<image(20261119-183059).png>)

---

### M04-20261119-020 | 2026-11-19 · TROUBLESHOOT

**Onderwerp:** `image(20261119-183549).png`  
**Beschrijving:** pfSense Advanced Log Filter wordt voorbereid, maar de bronpoort staat verkeerd gefilterd.  
**Bewijsgrens:** Filtervoorbereiding; geen sluitend bewijs uit deze selectie.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `d7cbf1551efc6b6184c718bc4bd70fbe8d45531cdab2c0b6c612182696246a3a`

![M04-20261119-020 | TROUBLESHOOT](<image(20261119-183549).png>)

---

### M04-20261119-021 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-183623).png`  
**Beschrijving:** pfSense toont geblokkeerde LAB→PLC01-verzoeken op TCP/502 in de firewalllogs.  
**Bewijsgrens:** Correlatie voor de negatieve Modbus-test; beperkte scope.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `0dda113c639a8d4a540b6910130885087a37f254411be648cb58f72ea1624987`

![M04-20261119-021 | LOG](<image(20261119-183623).png>)

---

### M04-20261119-022 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-183816).png`  
**Beschrijving:** CLIENT01 voert een TCP/1881-verbindingsproef richting FUXA01 uit; testoutput is zichtbaar.  
**Bewijsgrens:** Tussenstadium; eindresultaat volgt in volgend beeld.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2253081072222f9ba05367f49e1d993acc9e20861baaf9e86e0feb36b395a2cf`

![M04-20261119-022 | TEST](<image(20261119-183816).png>)

---

### M04-20261119-023 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-184048).png`  
**Beschrijving:** CLIENT01 in LAB toont een mislukte TCP/1881-verbinding richting FUXA01.  
**Bewijsgrens:** Negatieve FUXA-beheertest, te combineren met firewalllog.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `bdda5bff2af5da3d249ffa3d5b5110214096dede3d6d628971baad31555615a6`

![M04-20261119-023 | TEST](<image(20261119-184048).png>)

---

### M04-20261119-024 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-184425).png`  
**Beschrijving:** pfSense-log laat geblokkeerd LAB→FUXA01-verkeer op TCP/1881 zien.  
**Bewijsgrens:** Deny voor dit protocol en deze route, geen universele isolatie-PASS.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2c610a6c15b4f57fde84e2c862f09b9e8a7f6e753d33f59ec058f4a5b5d64c84`

![M04-20261119-024 | LOG](<image(20261119-184425).png>)

---

### M04-20261119-025 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-184701).png`  
**Beschrijving:** PLC01-terminal toont IP-routing via de OT-gateway.  
**Bewijsgrens:** Routeringsconfiguratie; bereikbaarheid niet afleidbaar uit een routetabel alleen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `32669793a67c8a73d85ff3327f314ef7e8f464ea6777090e67a9c37081f72b27`

![M04-20261119-025 | CONFIG](<image(20261119-184701).png>)

---

### M04-20261119-026 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-184915).png`  
**Beschrijving:** PLC01 voert een ICMP-test richting LAB uit en ontvangt geen antwoorden.  
**Bewijsgrens:** Verlies is zichtbaar; oorzaak bevestigen aan de hand van firewalllogs.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5709b0bd569894db17b7f62ecac7f12c3917ca596c4cdb2ac282b2719e891635`

![M04-20261119-026 | TEST](<image(20261119-184915).png>)

---

### M04-20261119-027 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-185019).png`  
**Beschrijving:** pfSense-logs tonen geblokkeerde ICMP-pakketten van PLC01 richting LAB.  
**Bewijsgrens:** Correlatie bij de mislukte PLC01→LAB-ping.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `70a94a0788c091eec13238c2a56852e9e60e232fad92a2475b6cc6d84c20a7f4`

![M04-20261119-027 | LOG](<image(20261119-185019).png>)

---

### M04-20261119-028 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-185133).png`  
**Beschrijving:** PLC01 probeert via ICMP een extern adres te bereiken; alle pakketten gaan verloren.  
**Bewijsgrens:** Isolatieobservatie; internetbeleid beperken tot getoonde proef.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `b8d4ed966ceb8fea38a4b2cdce87774600536c1212e0bdd7802490253d34f9d3`

![M04-20261119-028 | TEST](<image(20261119-185133).png>)

---

### M04-20261119-029 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-185239).png`  
**Beschrijving:** pfSense registreert geblokkeerde ICMP-pakketten van PLC01 richting internet.  
**Bewijsgrens:** Bevestigt blokkade van dit ICMP-verkeer.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2984f2929068471fb9aea66a13325884d7e1c92b856a97220a9cbf7edde43267`

![M04-20261119-029 | LOG](<image(20261119-185239).png>)

---

### M04-20261119-030 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-185526).png`  
**Beschrijving:** PLC01 probeert een externe HTTPS-verbinding op TCP/443 te openen en krijgt een timeout.  
**Bewijsgrens:** Negatieve applicatiebereikbaarheidstest; DNS/TLS-oorzaken apart beoordelen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `fc610938f20964644cc6b1f6153c0ab568a1a11bba29d92b570589249401c6a7`

![M04-20261119-030 | TEST](<image(20261119-185526).png>)

---

### M04-20261119-031 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-185648).png`  
**Beschrijving:** pfSense toont geblokkeerd PLC01→internet-verkeer richting TCP/443.  
**Bewijsgrens:** Logondersteuning voor de HTTPS-test.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `f1f61c92b6b8cd4a17f2893d6c17fe09edf4c7777dd464900acaf6f280562787`

![M04-20261119-031 | LOG](<image(20261119-185648).png>)

---

### M04-20261119-032 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-191122).png`  
**Beschrijving:** Alternatief/logoverzicht van eerder vastgelegde PLC01→internet TCP/443-blockevents.  
**Bewijsgrens:** Herhaalde weergave; niet tellen als onafhankelijke extra test.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c27c219b81aea5655173430cb55197454ef3abcace90b4a8ff89b25506223766`

![M04-20261119-032 | LOG](<image(20261119-191122).png>)

---

### M04-20261119-033 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-191317).png`  
**Beschrijving:** FUXA01 probeert een externe HTTPS-verbinding via TCP/443 en krijgt geen succesvolle verbinding.  
**Bewijsgrens:** Negatieve bereikbaarheidsproef vanaf FUXA01.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `1441749208e8c0d60182777cbc0a21d113951b58006052eefed6c63177f3f4cb`

![M04-20261119-033 | TEST](<image(20261119-191317).png>)

---

### M04-20261119-034 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-191428).png`  
**Beschrijving:** pfSense toont geblokkeerde HTTPS-pogingen van FUXA01 richting internet.  
**Bewijsgrens:** Correlatie bij de FUXA01-HTTPS-timeout.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `95a104747835c3b9873f9d0a5a61ddc4f58936e6f50b61ee8664c493afe3131f`

![M04-20261119-034 | LOG](<image(20261119-191428).png>)

---

### M04-20261119-035 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-191629).png`  
**Beschrijving:** FUXA01 voert een ICMP-ping richting LAB uit met volledig pakketverlies.  
**Bewijsgrens:** Mislukte ICMP-test, geen zelfstandig sluitend bewijs van firewalloorzaak.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2bd354613692f2dd5bc4560556c1b0cc75811e65757f0d270f7b722ed6bc44ef`

![M04-20261119-035 | TEST](<image(20261119-191629).png>)

---

### M04-20261119-036 | 2026-11-19 · TROUBLESHOOT

**Onderwerp:** `image(20261119-191707).png`  
**Beschrijving:** pfSense toont nog een filter uit de eerdere HTTPS-controle vóór de FUXA01→LAB-logcontrole.  
**Bewijsgrens:** Voorbereidingsbeeld; niet als nieuwe ICMP-blocklog tellen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c1fb890ef02941c91f1a3ae8b75906282671cb045e5e9545c951df0552632199`

![M04-20261119-036 | TROUBLESHOOT](<image(20261119-191707).png>)

---

### M04-20261119-037 | 2026-11-19 · LOG

**Onderwerp:** `image(20261119-191810).png`  
**Beschrijving:** pfSense laat geblokkeerde ICMP-pakketten van FUXA01 richting LAB zien.  
**Bewijsgrens:** Ondersteunt de negatieve FUXA01→LAB-ping.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `5b67751a174bad6bc907d8ecff096b7d9aec95db4084e57713d80fdf2af2185c`

![M04-20261119-037 | LOG](<image(20261119-191810).png>)

---

### M04-20261119-038 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-192047).png`  
**Beschrijving:** PowerShell op de Lenovo-beheerhost toont geslaagde, beperkte TCP-bereikbaarheid naar beheerpoorten 8080 (PLC01) en 1881 (FUXA01).  
**Bewijsgrens:** Beheerroute is niet hetzelfde als onbeperkte LAB→OT-toegang.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `f99a3e4a8c6edd88c78fe4d1c7d0990eaf8b6c3ece549ff1472a603653d58b26`

![M04-20261119-038 | TEST](<image(20261119-192047).png>)

---

### M04-20261119-039 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-192436).png`  
**Beschrijving:** pfSense LAB-regeloverzicht toont een tijdelijke brede uitgaande internetregel vóór uitschakeling.  
**Bewijsgrens:** Potentiële uitzondering; status van de regels op dit beeld onderscheiden van eindstatus.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c777f5da2b41bd36525b58d89c7ef36472bbf93a563463e9fe71c6e4409b399e`

![M04-20261119-039 | CONFIG](<image(20261119-192436).png>)

---

### M04-20261119-040 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-192622).png`  
**Beschrijving:** Detailpagina van de tijdelijke LAB-firewallregel toont bron, bestemming, actie en beschrijving.  
**Bewijsgrens:** Instellingssnapshot, geen wijzigingsbewijs.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `ef83ce0c699fb605050eef60bb6500046ec9ef9a2c3b94295ce68a8c4a70c85a`

![M04-20261119-040 | CONFIG](<image(20261119-192622).png>)

---

### M04-20261119-041 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-193838).png`  
**Beschrijving:** pfSense Backup & Restore toont opties voor een versleutelde configuratie-export.  
**Bewijsgrens:** De aanwezigheid van opties bewijst niet dat een geldige back-up is gedownload.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `1d17fb79cbf89e9b82fca3d52f48e376b020783f417559e9cfe996ac3ec4b91b`

![M04-20261119-041 | CONFIG](<image(20261119-193838).png>)

---

### M04-20261119-042 | 2026-11-19 · TROUBLESHOOT

**Onderwerp:** `image(20261119-193933).png`  
**Publicatie:** beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan image(20261119-193838).png; het origineel blijft privé bewaard)  
**Beschrijving:** Een tweede pfSense Backup & Restore-weergave toont versleutelingsopties en een validatie-/invoerwaarschuwing.  
**Bewijsgrens:** Geen geslaagde, herstelde back-up aangetoond.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** vervallen

*Beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan image(20261119-193838).png; het origineel blijft privé bewaard).*

---

### M04-20261119-043 | 2026-11-19 · FIX

**Onderwerp:** `image(20261119-194117).png`  
**Beschrijving:** pfSense LAB-regeloverzicht toont de tijdelijke uitgaande regel uitgeschakeld en dat de wijziging is toegepast.  
**Bewijsgrens:** Configuratiewijziging zichtbaar; effect toetsen met regressieproeven.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `4ed523544372a80301f7e48440ca716e69df0361103336a56a12eb07f814f469`

![M04-20261119-043 | FIX](<image(20261119-194117).png>)

---

### M04-20261119-044 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-194505).png`  
**Beschrijving:** Volledig afgeschermde weergave (volgens de registratie van CLIENT01); netwerkgegevens en testuitkomsten zijn in het gepubliceerde beeld niet zichtbaar.  
**Bewijsgrens:** Geen zichtbaar bewijs van DNS-resolutie of connectiviteit; die uitkomst is uit dit beeld niet af te leiden en wordt hier niet geclaimd. Bestaande teststatussen zijn ongewijzigd.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `977cf87f81c8374cf8a1ab138ea1c2e4c89d4aaaa358ce0ce42449c4e4501499`

![M04-20261119-044 | TEST](<image(20261119-194505).png>)

---

### M04-20261119-045 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-194856).png`  
**Beschrijving:** Na uitschakelen van de tijdelijke regel toont CLIENT01 opnieuw mislukte verbindingen richting PLC01/FUXA01.  
**Bewijsgrens:** Beperkte negatieve regressietest; vergelijken met de firewalllogs.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `ee453f6cd2ed79ee35a90d3a6fd8cfbeeed272c0db269f61dde6bf4af35be25e`

![M04-20261119-045 | TEST](<image(20261119-194856).png>)

---

### M04-20261119-046 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-195238).png`  
**Beschrijving:** pfSense OT-regeloverzicht toont een uitgeschakelde tijdelijke firewallregel.  
**Bewijsgrens:** Regelstatus zichtbaar, geen volledige OT-policy-review.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `1db21b8935556be72a329f2d67117fefea462bf5f24b7dbbec7316edc3c39bb5`

![M04-20261119-046 | CONFIG](<image(20261119-195238).png>)

---

### M04-20261119-047 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-195351).png`  
**Beschrijving:** pfSense Floating-regeloverzicht meldt dat er geen floating firewallregels zijn geconfigureerd.  
**Bewijsgrens:** Momentopname, geen bewijs van alle mogelijke verkeerspaden.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `1c2814243f188a2f623b00451e6403690c27e5a5cf20dd2fc82dd13a1db01fe0`

![M04-20261119-047 | CONFIG](<image(20261119-195351).png>)

---

### M04-20261119-048 | 2026-11-19 · TROUBLESHOOT

**Onderwerp:** `image(20261119-195706).png`  
**Beschrijving:** pfSense State Table-filter toont geen bijpassende state voor CLIENT01.  
**Bewijsgrens:** Ontbrekende state is geen onafhankelijk bewijs van een specifieke firewall-deny.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `7fd815c3062e6e1ab3b45f80b5bead0b612988bd93a85f1e17c0de58b9ef40f0`

![M04-20261119-048 | TROUBLESHOOT](<image(20261119-195706).png>)

---

### M04-20261119-049 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-195743).png`  
**Beschrijving:** pfSense LAN-regeloverzicht toont zowel specifieke beheerregels als brede standaard-allow-regels.  
**Bewijsgrens:** Reviewpunt: daadwerkelijke exposure hangt van regelvolgorde en relevante interface af.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `e83aaf39b1d42a7f75089edd9c3d3bf9c82f53711e6c678ed93c79bfcc1dfa02`

![M04-20261119-049 | CONFIG](<image(20261119-195743).png>)

---

### M04-20261119-050 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-195836).png`  
**Beschrijving:** Detailpagina van de brede LAN IPv4-allow-regel toont de bron-/bestemmingsscope en actie Pass.  
**Bewijsgrens:** Configuratieobservatie; afgedwongen toegang niet rechtstreeks getest.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `495b4197a065a0f16d9701a167e548d76144424534aaa66400ad31148785d3aa`

![M04-20261119-050 | CONFIG](<image(20261119-195836).png>)

---

### M04-20261119-051 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-195933).png`  
**Beschrijving:** Detailpagina van een brede LAN IPv6-allow-regel toont actie Pass en ruime bron-/bestemmingsscope.  
**Bewijsgrens:** IPv6-policy aandachtspunt, niet automatisch bewijs voor een bereikbaar IPv6-pad.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `82e21008fd19fede9cce9065e519157a2289c9bd8b5505110fdde3a97d81959a`

![M04-20261119-051 | CONFIG](<image(20261119-195933).png>)

---

### M04-20261119-052 | 2026-11-19 · CONFIG

**Onderwerp:** `image(20261119-200026).png`  
**Beschrijving:** pfSense OT-interfaceconfiguratie toont IPv6 Configuration Type op None.  
**Bewijsgrens:** Interface-instelling; andere IPv6-paden blijven afzonderlijk te toetsen.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `c246f5e518e42974c5cedadacda40de3c76c53c8da98a5b3fe2957d43158ad5e`

![M04-20261119-052 | CONFIG](<image(20261119-200026).png>)

---

### M04-20261119-053 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-200227).png`  
**Beschrijving:** PLC01-terminal toont IPv6-adressen en routetabel zonder zichtbare bruikbare globale IPv6-route.  
**Bewijsgrens:** Momentopname; link-local IPv6 kan nog aanwezig zijn.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `2ccf436fcc7423411f89356ba579a0fb091c509b7ab18b1817cfeb58ae4d7b82`

![M04-20261119-053 | TEST](<image(20261119-200227).png>)

---

### M04-20261119-054 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-200353).png`  
**Publicatie:** beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan image(20261119-200227).png; het origineel blijft privé bewaard)  
**Beschrijving:** Herhaalde PLC01-terminalweergave van de IPv6-route- en adrescontrole.  
**Bewijsgrens:** Duplicaat/aanvullende zichtbaarheid, geen nieuwe onafhankelijke test.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** vervallen

*Beeld niet meer gepubliceerd (curatie 3-12-2026: byte-identiek aan image(20261119-200227).png; het origineel blijft privé bewaard).*

---

### M04-20261119-055 | 2026-11-19 · TEST

**Onderwerp:** `image(20261119-200554).png`  
**Beschrijving:** FUXA01-terminal toont IPv6-adressen en routetabel zonder zichtbare bruikbare globale IPv6-route.  
**Bewijsgrens:** Momentopname; link-local IPv6 is niet hetzelfde als extern IPv6-bereik.  
**SHA-256 (alleen publiek gesaneerde afgeleide):** `69ce204c180f6bbf5fd8eebd14c0d359d12091261b5a65e95f27c359480f618b`

![M04-20261119-055 | TEST](<image(20261119-200554).png>)