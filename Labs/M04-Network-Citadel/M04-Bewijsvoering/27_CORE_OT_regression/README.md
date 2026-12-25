# M04 fase 27 · OT-regressie, tijdbron en negatieve proeven F19–F21

Synthetische adressen staan alleen in deze tekst, naast de officiële alias. De beelden tonen aliaslabels of maskers ([adresplan](../../../../Architectuur/README.md#12-synthetisch-adresplan-sna)).

**14–15 december 2026 · dertien gesaneerde screenshots.** Selectie uit de private reeks van 40 screenshots en 3 video-opnamen (AC05-gezondheid, PLC01-nulmeting, NTP voor PLC01, OpenPLC- en FUXA-terugkoppeling, pfSense-regels en de negatieve proeven F19–F21).

[Missiedossier](../../README.md) · [Galerij per fase](../../M04-GALERIJ.md) · [CSV-manifest](M04-EVIDENCE-PHASE27.csv) · [SHA-256](SHA256SUMS.txt) · [Saneringsrapport](M04-PHASE27-SANITIZATION-REPORT.md)

**Status:** de NTP-synchronisatie van PLC01 en de negatieve proeven F19 (HTTP), F20 (DNS) en F21 (NTP) naar internet zijn **TESTED / scoped PASS**: telkens één client, één doel en één protocol, met het bijpassende firewalllog. De AC05-gezondheid, het OpenPLC-dashboard, de FUXA-verbinding en de OT-regels zijn **OBSERVED**. De START/STOP-cyclus van de motor is als video vastgelegd; die opnamen blijven Private, onder meer omdat er een inlogdialoog in staat. Er is geen reboot- of uitvalproef uitgevoerd. Dit is geen formele acceptatie en geen statuspromotie.

**Tijden:** de gastklokken staan op UTC, de pfSense-weergave op CET (UTC+1). 00:04 UTC op PLC01 is dus 01:04 in het firewalllog.

**Extern adres:** het internetdoel van F19–F21 is een publiek adres zonder alias in dit dossier. Het is in de beelden afgedekt als REDACTED_IP en heet in de tekst “extern internetadres”.

### M04-20261215-003 · Wazuh-server: diensten en agent FUXA01 actief

**Beeld 01 · M04-AC05 · TEST.** De vier Wazuh-diensten (manager, indexer, dashboard, filebeat) melden active. De agentlijst toont agent 002 (OT-FUXA-AGENT) op FUXA01_OT_IP (synthetisch `10.84.70.24`) als Active. Schijf en netwerkinterface zijn ter context opgevraagd. Dit is een gezondheidsmoment (OBSERVED): geen nieuw event, geen FIM-test en geen rebootproef.

![M04-20261215-003 · Wazuh-server: diensten en agent FUXA01 actief](01-ac05-wazuh-diensten-en-agent-actief.png)

### M04-20261215-004 · FUXA01: agent, container, tijd en netwerk

**Beeld 02 · M04-AC05 · TEST.** Op FUXA01 melden de opgevraagde diensten active en is de Wazuh-agent enabled. De FUXA-container draait (poort 1881). De klok is gesynchroniseerd via PFSENSE_OT_IP (synthetisch `10.84.70.1`); de standaardroute loopt via dezelfde gateway. Gezondheidsmoment (OBSERVED): het begin van de opdrachtlijst valt buiten beeld, geen rebootproef.

![M04-20261215-004 · FUXA01: agent, container, tijd en netwerk](02-ac05-fuxa01-container-tijd-en-netwerk.png)

### M04-20261215-016 · PLC01: tijdsynchronisatie via pfSense OT

**Beeld 03 · M04-NTP-PLC01 · TEST.** PLC01 krijgt een drop-in met pfSense OT als primaire en fallbacktijdbron. Na een herstart van timesyncd is de klok gesynchroniseerd: stratum 2, vijf pakketten, offset −4,094 ms. Linkservers zijn leeg. TESTED / scoped PASS voor één client en één meetmoment; geen reboot en geen onafhankelijke tweede bron.

![M04-20261215-016 · PLC01: tijdsynchronisatie via pfSense OT](03-plc01-timesync-via-pfsense.png)

### M04-20261215-017 · pfSense: NTP-passlog van PLC01

**Beeld 04 · M04-NTP-PLC01 · LOG.** Het OT-firewalllog is gefilterd op PLC01_OT_IP (synthetisch `10.84.70.13`), PFSENSE_OT_IP en UDP/123. Het toont vijf groene passregels via de PLC01-NTP-regel. Het log toont toegelaten aanvragen; de synchronisatie zelf blijkt uit beeld 03.

![M04-20261215-017 · pfSense: NTP-passlog van PLC01](04-plc01-pfsense-firewalllog-ntp-pass.png)

### M04-20261215-018 · OpenPLC: dashboard Running

**Beeld 05 · M04-AC01-AC03 · TEST.** Het OpenPLC-dashboard toont het programma M04 Motor Simulation v1.0 met status Running. In het runtimelog starten de listeners op poort 502 (Modbus) en 44818 (EtherNet/IP). OBSERVED: geen bereikbaarheidstest en geen gecontroleerde reboot. De START/STOP-cyclus is als video vastgelegd en blijft Private.

![M04-20261215-018 · OpenPLC: dashboard Running](05-openplc-dashboard-running.png)

### M04-20261215-025 · FUXA: Modbus-verbinding naar PLC01

**Beeld 06 · M04-AC02-AC03 · TEST.** De verbindingsinstellingen in FUXA tonen PLC01-MOTOR als ModbusTCP naar PLC01_OT_IP:502, polling 1000 ms, status Ok en enabled. Geen pakketinspectie. De terugkoppeling van FUXA en PLC tijdens START en STOP is als video vastgelegd en blijft Private.

![M04-20261215-025 · FUXA: Modbus-verbinding naar PLC01](06-fuxa-modbus-verbinding-plc01.png)

### M04-20261215-031 · pfSense: regels op de OT-interface

**Beeld 07 · M04-AC04-AC07 · CONFIG.** De OT-interface heeft twee NTP-regels (FUXA01 en PLC01 naar pfSense, UDP/123), één regel van FUXA01 naar Wazuh op TCP/1514 en een uitgeschakelde tijdelijke ICMP-regel. Momentopname (OBSERVED); regeltellers bewijzen geen SIEM-ingestie.

![M04-20261215-031 · pfSense: regels op de OT-interface](07-pfsense-ot-regels.png)

### M04-20261215-037 · F19: HTTP van PLC01 naar internet faalt

**Beeld 08 · M04-F19 · TEST.** PLC01 heeft één route via PFSENSE_OT_IP en een gesynchroniseerde klok. Een HTTP-verzoek naar een extern internetadres eindigt in een timeout (curl 28 na 5002 ms). Bij de eerste poging was een optie gesplitst getypt (Bad hostname); de herhaling met --noproxy is de geldige proef. TESTED / scoped PASS in combinatie met beeld 09.

![M04-20261215-037 · F19: HTTP van PLC01 naar internet faalt](08-f19-plc01-http-timeout.png)

### M04-20261215-038 · pfSense: HTTP-blocks van PLC01

**Beeld 09 · M04-F19 · LOG.** Het OT-firewalllog toont tien SYN-blocks van PLC01 naar TCP/80 op het externe adres, via de standaard-deny. De vijf van 01:04:21–25 (CET) horen bij de herhaalde proef van beeld 08 (00:04 UTC); de vijf oudere bij de eerste poging. Eén doel en één protocol.

![M04-20261215-038 · pfSense: HTTP-blocks van PLC01](09-f19-pfsense-firewalllog-http-block.png)

### M04-20261215-039 · F20: DNS van PLC01 naar internet faalt

**Beeld 10 · M04-F20 · TEST.** Een DNS-query van PLC01 voor example.com naar een externe resolver geeft geen antwoord: communications error, timed out, no servers could be reached. Boven in beeld staat ter context nog de F19-proef. TESTED / scoped PASS in combinatie met beeld 11; alleen deze resolver en UDP/53.

![M04-20261215-039 · F20: DNS van PLC01 naar internet faalt](10-f20-plc01-dns-timeout.png)

### M04-20261215-040 · pfSense: DNS-block van PLC01

**Beeld 11 · M04-F20 · LOG.** Het OT-firewalllog toont één UDP/53-datagram van PLC01 naar de externe resolver, geblokkeerd door de standaard-deny om 01:08:56 (CET), binnen het tijdvenster van beeld 10.

![M04-20261215-040 · pfSense: DNS-block van PLC01](11-f20-pfsense-firewalllog-dns-block.png)

### M04-20261215-042 · F21: FUXA01 stuurt UDP/123 naar internet

**Beeld 12 · M04-F21 · TEST.** FUXA01 is gesynchroniseerd via PFSENSE_OT_IP (twaalf pakketten, offset −902 µs). Daarna stuurt netcat een testpayload naar UDP/123 op een extern internetadres; er komt geen antwoord. De payload is geen geldige NTP-query; de blokkade blijkt uit beeld 13. TESTED / scoped PASS.

![M04-20261215-042 · F21: FUXA01 stuurt UDP/123 naar internet](12-f21-fuxa01-netcat-ntp-extern.png)

### M04-20261215-043 · pfSense: NTP-block van FUXA01

**Beeld 13 · M04-F21 · LOG.** Het OT-firewalllog toont één UDP/123-datagram van FUXA01 naar het externe adres, geblokkeerd door de standaard-deny om 01:13:31 (CET), op hetzelfde moment als beeld 12. Eén UDP-pad; geen algemene isolatieclaim.

![M04-20261215-043 · pfSense: NTP-block van FUXA01](13-f21-pfsense-firewalllog-ntp-block.png)
