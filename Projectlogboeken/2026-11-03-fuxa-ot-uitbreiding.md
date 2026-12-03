# Projectlog | 2–3 november 2026
## OT-uitbreiding: FUXA SCADA/HMI op Ubuntu Server

**Missiecontext:** M04 Network Citadel (OT-keten)
**Type:** technische implementatie en troubleshooting · **Publicatievorm:** nieuwe gesaneerde samenvatting

### Wat is gebouwd

| Component | Resultaat | Status |
|---|---|---|
| HMI-VM (FUXA01) | 2 vCPU, 2 GB RAM, 20 GB schijf; Ubuntu Server 24.04.5 LTS | IMPLEMENTED |
| Tijdelijk netwerk | VMware-NAT met DHCP via Netplan, uitsluitend voor installatie | PASS voor gerichte egress/DNS-test |
| Docker + FUXA | Container met restartbeleid en eigen volumes; webinterface op TCP/1881 | DEPLOYED; imageversie niet gepind |
| FUXA-editor | Bereikbaar; nog geen apparaat of PLC gekoppeld | PASS (bereikbaarheid) |

### Troubleshooting

1. De netwerkinterface stond uit en er was geen Netplan-configuratie. Een eerste YAML-poging faalde op inspringing; een correct geschreven bestand met beperkte rechten loste het op (3/3 pings, DNS werkt).
2. Een meerregelig `docker run`-commando miste zijn prefix. Als één regel opnieuw uitgevoerd startte de container.
3. Na een herstart was de webinterface weer bereikbaar.

### Grenzen

- Het NAT-netwerk is tijdelijk; OT-zone, trust boundary en negatieve segmentatietests zijn **niet uitgevoerd**. Een bereikbare UI bewijst geen isolatie.
- FUXA-authenticatie, RBAC en TLS zijn **NOT VERIFIED**. Patchstatus open.
- Geen OpenPLC-koppeling, Modbus-telemetrie, IDS- of SIEM-detectie aangetoond.

### Vervolg (toen gepland)

OpenPLC als aparte VM, daarna FUXA ↔ OpenPLC via Modbus TCP, een SIEM-VM en later een gescheiden OT-zone achter pfSense. Zie [5 november](2026-11-05-openplc-installatie.md) en [6 november](2026-11-06-m04-network-citadel-ot-baseline.md).

### Les

Controleer bij een netwerkprobleem eerst de basis (interface, configuratiebestand) voordat je complexere oorzaken zoekt.
