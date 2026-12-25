# 15 december 2026 | M04 Network Citadel: bediening, tijdbron en netwerkgrenzen

**Status:** Gesaneerd sessieverslag. Bedieningscyclus, interne tijdbron en drie gerichte blokkades TESTED / scoped PASS. Acceptatie blijft open.

In het simulatielab volgde ik een start- en stopcyclus tegelijk op het bedieningsscherm (`FUXA01_OT_IP`, synthetisch `10.84.70.24`) en de controller (`PLC01_OT_IP`, synthetisch `10.84.70.13`). Beide toonden eerst rust, daarna bedrijf en ten slotte opnieuw rust. De alarmwaarde bleef uit.

De twee systemen gebruikten de interne tijdbron op de firewall (`PFSENSE_OT_IP`, synthetisch `10.84.70.1`). Bij drie gerichte uitgaande proeven (F19, F20 en F21) heb ik de tijdstippen van de client vergeleken met de blokkeringen in het firewalllog. Dat onderbouwt alleen de geteste verbindingen. Alternatieve routes en herstel vragen nog afzonderlijke beoordeling.

De monitoringagent was actief. De volledige verwerking van nieuwe gebeurtenissen is in deze ronde niet opnieuw getest. AC04, AC05 en AC07 blijven **PENDING**.

[Gesaneerde beelden, fase 27](../Labs/M04-Network-Citadel/M04-Bewijsvoering/27_CORE_OT_regression/README.md)
