# Ubuntu Server + Cockpit | Servicekaart

**Status:** Ubuntu Server 24.04 LTS en Cockpit **IMPLEMENTED**. De beschikbaarheid en beheerfunctie zijn in gerichte eerdere tests bevestigd.

## Componenten

Ubuntu levert Linux-systeembeheer, systemd-services, shellbeheer en netwerkdiagnostiek. Cockpit is een lokale webbeheerinterface om het beheerwerk via het gescheiden lab uit te voeren.

## Interfaces en officiële aliassen

| Interface | Netwerk | Synthetisch IPv4 (alias) | Synthetisch IPv6 (alias) | Synthetische MAC (alias) |
|---|---|---|---|---|
| LAB-interface | LAB | `10.84.40.14/24` (`LAB_NET_IP`) | `fe80::200:5eff:fe00:53b9` (`LAB_NET_IPV6_LL`) | `00:00:5E:00:53:B9` (`LAB_NET_MAC`), niet gemeten |
| Beheerinterface (Cockpit) | MGMT, host-only | `10.84.30.16/24` (`MGMT_NET_IP`) | `fe80::200:5eff:fe00:5355` (`MGMT_NET_IPV6_LL`) | `00:00:5E:00:53:55` (`MGMT_NET_MAC`), niet gemeten |
| Tijdelijke update-interface | WAN-SIM (VMware NAT) | `10.84.20.140/24` (`NET_02_IP`) | `fe80::200:5eff:fe00:5376` (`NET_02_IPV6_LL`) | `00:00:5E:00:53:76` (`NET_02_MAC`), niet gemeten |

De rollen van deze interfaces zijn vastgelegd op 25–30 oktober. Of de beheer- en update-interface na de pfSense-test van 26 oktober weer in hun normale toestand staan, is **NOT VERIFIED**. `LAB_NET_IP` heeft historisch dezelfde waarde als `DC01_LAB_IP` (**TWIJFEL**, gelijktijdig gebruik niet aangetoond). Alle getoonde adressen zijn synthetisch; werkelijke adressen worden niet gepubliceerd. "Niet gemeten" betekent dat de echte MAC niet is vastgelegd.

## Beheercontroles

1. Controleer service en luisterpoort vanuit een toegestane beheerscope.
2. Verifieer toegangsrechten en voorkom onnodig publiek bereikbare beheerservices.
3. Houd beheer-, LAB- en tijdelijke updateverbindingen uit elkaar.
4. Leg alleen gesaneerde systeem- en netwerkobservaties vast.

## Bekende beperking

Niet alle Cockpit-netwerkfuncties zijn zonder aanvullende NetworkManager-integratie beschikbaar. Een onnodige overstap van netwerkbeheerder wordt uitgesteld als dit bestaande toegang of routes kan verbreken.

**Beperking:** geen claim dat containerdiensten, private cloud of onafhankelijke hersteltests al in productie zijn.
