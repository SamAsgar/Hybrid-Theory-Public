# M04 fase 26 · F21 tijdsynchronisatie via pfSense OT

Synthetische adressen staan alleen in deze tekst, naast de officiële alias. De beelden tonen aliaslabels of maskers ([adresplan](../../../../Architectuur/README.md#12-synthetisch-adresplan-sna)).

**5 december 2026 · twee gesaneerde screenshots.** Selectie uit de private reeks van 4–5 december (35 opnamen; F20–F23 en de AC09-overdracht).

[Missiedossier](../../README.md) · [Galerij per fase](../../M04-GALERIJ.md) · [Daglog 5 december](../../../../Projectlogboeken/2026-12-05-ac09-overdracht-phoenix-recovery.md) · [CSV-manifest](M04-EVIDENCE-PHASE26.csv) · [SHA-256](SHA256SUMS.txt) · [Saneringsrapport](M04-PHASE26-SANITIZATION-REPORT.md)

**Ontwerpbesluit 5 december:** FUXA01 gebruikt alleen de OT-interface van pfSense als primaire en fallbacktijdbron. De aanvullende positieve proef op dit pad is **TESTED / scoped PASS**: de client is gesynchroniseerd en het firewalllog toont acht regelmatches. De externe NTP-blokkade van 20 november is een afzonderlijke negatieve proef. Er is geen reboot-, uitval- of brede isolatietest uitgevoerd. AC04/AC07 staan integraal **PENDING**; dit is geen formele acceptatie.

### M04-20261205-021 · FUXA01: tijdsynchronisatie via pfSense OT

**Beeld 01 · M04-F21 · TEST.** Na correctie van de fallback toont FUXA01 de systeem- en fallbacktijdbron PFSENSE_OT_IP (synthetisch `10.84.70.1`) en geen linkservers. De status is synchronized yes, met twee pakketten en een offset van −144 µs. De tijdzone is UTC. Eén client en één meetmoment. Geen reboot-, uitval- of brede isolatietest.

![M04-20261205-021 · FUXA01: tijdsynchronisatie via pfSense OT](01-f21-fuxa01-timesync-via-pfsense.png)

### M04-20261205-022 · pfSense: NTP-passlog van FUXA01

**Beeld 02 · M04-F21 · LOG.** Het pfSense-firewalllog is gefilterd op bron, doel en poort. Het toont acht groene passregels voor UDP van FUXA01_OT_IP (synthetisch `10.84.70.24`) naar PFSENSE_OT_IP:123 via de F21-regel. Het log toont toegelaten aanvragen; de synchronisatie zelf blijkt uit het clientbeeld. De tracker-ID en de bronpoorten zijn afgedekt.

![M04-20261205-022 · pfSense: NTP-passlog van FUXA01](02-f21-pfsense-firewalllog-ntp-pass.png)
