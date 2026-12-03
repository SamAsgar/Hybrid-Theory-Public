# Projectlog | 5 november 2026
## OT-uitbreiding: OpenPLC Runtime op een eigen Ubuntu Server-VM

**Missiecontext:** M04 Network Citadel (AC01)
**Type:** technische implementatie · **Publicatievorm:** nieuwe gesaneerde samenvatting

### Wat is gebouwd

| Component | Resultaat | Status |
|---|---|---|
| PLC-VM (PLC01) | 2 vCPU, 2 GB RAM, 20 GB schijf; Ubuntu Server 24.04.5 LTS met LVM, zonder schijfversleuteling | INSTALLATION PASS |
| Tijdelijk netwerk | Hetzelfde VMware-NAT-netwerk als de HMI, alleen voor installatie | OBSERVED |
| SSH | Beheerlogin vanaf de host werkt | PASS |
| OpenPLC v3 | Gebouwd vanuit de upstream-repository; build *Compilation finished successfully* | INSTALLATION PASS; versie niet gepind |
| Webinterface | Login op TCP/8080; status *Stopped: Blank Program* | PASS (bereikbaarheid) |
| Autostart na reboot | Niet getest | NOT VERIFIED |

### Grenzen

- NAT met internet-egress was alleen voor de installatie nodig; de doelarchitectuur geeft de OT-zone geen internettoegang.
- De webinterface gebruikt HTTP zonder TLS. Protocolservers en SSH-hardening waren nog niet beoordeeld.
- Geen PLC-programma, Modbus-verkeer, FUXA-koppeling of snapshot in deze sessie.

### Vervolg

De motorsimulatie en de eerste FUXA-koppeling volgden in de late sessie: zie [6 november](2026-11-06-m04-network-citadel-ot-baseline.md). De autostartfout en -correctie zijn vastgelegd op [19 november](2026-11-19-m04-openplc-autostart-en-ot-regressie.md).

### Les

Pin de versie van software die je vanaf een upstream-repository bouwt; anders is exact deze build niet reproduceerbaar.
