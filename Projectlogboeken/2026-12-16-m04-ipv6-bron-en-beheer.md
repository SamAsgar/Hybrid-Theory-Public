# 16 december 2026 | M04 Network Citadel: IPv6 en beheerbesluiten

**Status:** Gesaneerd sessieverslag. IPv6-toestand OBSERVED; brede IPv6-regel uitgeschakeld. Geen nieuwe proef met TESTED-status. Acceptatie blijft open.

Ik controleerde of de systemen in het simulatienetwerk via IPv6 bereikbaar zijn. Op de controller, het bedieningsscherm en de firewall waren alleen lokale IPv6-adressen aanwezig, zonder IPv6-route naar buiten. De IPv6-proeven F22 en F23 zijn daarom niet van toepassing als netwerkpad. Dat is geen bewijs dat de firewall IPv6 blokkeert. Omdat het lab IPv6 niet gebruikt, heb ik de brede IPv6-toestemming op het beheernetwerk uitgeschakeld.

Daarnaast nam ik besluiten over de herkomst van eerdere testbronnen en over beheertoegang:

- De beheer-VM (`MGMT_NET_IP`, synthetisch `10.84.30.16`) geldt als representatieve bron voor F13–F15. Vanaf de oorspronkelijk voorgeschreven bron is niet zelf getest.
- De koppeling van CLIENT01 aan zijn MAC-adres (`CLIENT01_LAB_MAC`, synthetisch `00:00:5E:00:53:1E`) is geaccepteerd. De koppeling met eerdere proeven is aannemelijk, niet bewezen. Op deze datum had CLIENT01 de lease `10.84.40.120` (`CLIENT01_DHCP_IP`, lease 16 dec.).
- Eén beheertoegang blijft bewust bestaan, met een vastgelegd en geaccepteerd risico.

Segmentatie binnen het simulatienetwerk staat op de lijst voor later. Verdicts en formele acceptatie zijn niet gewijzigd. Er zijn geen beelden van deze sessie gepubliceerd.
