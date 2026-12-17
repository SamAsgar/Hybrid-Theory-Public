# M04 fase 27 · Publicatiecontrole

De beelden zijn gesaneerde afgeleide kopieën van Private-originelen (PUBLICATIEBELEID §3.2). Ze zijn buiten de checkout gemaakt; de originelen komen niet in deze repository. Gevoelige velden zijn onomkeerbaar afgedekt met ondoorzichtige vlakken en waar zinvol voorzien van een aliaslabel. Er staan geen synthetische IP-adressen in de beelden. Loopback (127.0.0.1) is toegestaan en blijft zichtbaar. Elk beeld heeft onderaan de zichtbare markering **SANITIZED EVIDENCE**, met evidence-ID en herkomst. Die balk is aan het beeld toegevoegd en bedekt geen inhoud.

**Controle:** tekstherkenning op het origineel voor adressen, prompts en identificatoren; handmatige vakken per regel voor terminalbeelden; daarna een visuele controle van het volledige eindbeeld op volledige resolutie en een tweede tekstherkenning op het eindbeeld. De PNG’s bevatten geen tekst- of EXIF-metadata. De gepubliceerde SHA-256-waarden staan in het [fasemanifest](SHA256SUMS.txt).

| Evidence-ID | Bestand | Afgedekt |
|---|---|---|
| M04-20261215-003 | [01-ac05-wazuh-diensten-en-agent-actief.png](01-ac05-wazuh-diensten-en-agent-actief.png) | zes prompts; serveradres als alias WAZUH_CURRENT_IP; agentadres als alias FUXA01_OT_IP; IPv6-adres. Bijgesneden tot het relevante deel van de console |
| M04-20261215-004 | [02-ac05-fuxa01-container-tijd-en-netwerk.png](02-ac05-fuxa01-container-tijd-en-netwerk.png) | gebruikersnaam; container-ID; tijdbron als alias PFSENSE_OT_IP; referentie-ID van de upstreambron; interfaceadressen als alias of REDACTED; IPv6-adressen; naam van de virtuele interface; prompt |
| M04-20261215-016 | [03-plc01-timesync-via-pfsense.png](03-plc01-timesync-via-pfsense.png) | acht prompts; zes tijdbronvelden als alias PFSENSE_OT_IP; referentie-ID van de upstreambron. Bijgesneden boven de eerste opdracht |
| M04-20261215-017 | [04-plc01-pfsense-firewalllog-ntp-pass.png](04-plc01-pfsense-firewalllog-ntp-pass.png) | filtervelden en tien adresvelden als alias (bronpoorten verwijderd, doelpoort 123 behouden); tracker-ID |
| M04-20261215-018 | [05-openplc-dashboard-running.png](05-openplc-dashboard-running.png) | niets: het beeld bevat geen adressen of accountgegevens |
| M04-20261215-025 | [06-fuxa-modbus-verbinding-plc01.png](06-fuxa-modbus-verbinding-plc01.png) | adres in de adresbalk als alias PFSENSE_MGMT_IP (poort 1881 behouden); PLC-adres als alias PLC01_OT_IP (poort 502 behouden) |
| M04-20261215-031 | [07-pfsense-ot-regels.png](07-pfsense-ot-regels.png) | acht adresvelden als alias FUXA01_OT_IP, PLC01_OT_IP, PFSENSE_OT_IP of WAZUH_CURRENT_IP, ook in de uitgeschakelde regel |
| M04-20261215-037 | [08-f19-plc01-http-timeout.png](08-f19-plc01-http-timeout.png) | prompts; routeadressen als alias of REDACTED_SUBNET; extern doeladres; referentie-ID van de upstreambron |
| M04-20261215-038 | [09-f19-pfsense-firewalllog-http-block.png](09-f19-pfsense-firewalllog-http-block.png) | filtervelden en twintig adresvelden (bronpoorten verwijderd, doelpoort 80 behouden); tracker-ID |
| M04-20261215-039 | [10-f20-plc01-dns-timeout.png](10-f20-plc01-dns-timeout.png) | prompts; tijdbron- en routeadressen als alias of REDACTED_SUBNET; extern resolveradres |
| M04-20261215-040 | [11-f20-pfsense-firewalllog-dns-block.png](11-f20-pfsense-firewalllog-dns-block.png) | filtervelden en adresvelden (bronpoort verwijderd, doelpoort 53 behouden); tracker-ID |
| M04-20261215-042 | [12-f21-fuxa01-netcat-ntp-extern.png](12-f21-fuxa01-netcat-ntp-extern.png) | tijdbronvelden als alias PFSENSE_OT_IP; referentie-ID; interface- en routeadressen als alias of REDACTED; IPv6-adressen; naam van de virtuele interface; prompts; extern doeladres |
| M04-20261215-043 | [13-f21-pfsense-firewalllog-ntp-block.png](13-f21-pfsense-firewalllog-ntp-block.png) | filtervelden en adresvelden (bronpoort verwijderd, doelpoort 123 behouden); tracker-ID |

**Niet gepubliceerd:** 27 screenshots en de drie video-opnamen. Het gaat om tussenstanden van de editor en het regelformulier, dubbele of routinematige weergaven, beelden met te veel identificatoren (LAN-regels, portforwards, NAT) en de video’s (één bevat een inlogdialoog). Ze blijven Private. Dit rapport is geen volledige privacy- of acceptatie-PASS.
