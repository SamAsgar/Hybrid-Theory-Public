# Projectlog | 27–28 oktober 2026
## Installatiemedia, hostcapaciteit en Windows Server 2025-installatie

**Missiecontext:** M01 Hypervisor Fortress (hostcapaciteit) · M03 Identity Dominion (domeincontroller-basis)
**Type:** voorbereiding en installatiesessie · **Publicatievorm:** nieuwe gesaneerde samenvatting van het private sessielog

### Wat is gedaan

- **Installatiemedia gecontroleerd.** GNS3 2.2.61 (desktop en VMware-VM) en een Windows 11 Enterprise-evaluatie-ISO stonden klaar. Een eerst gekoppelde Windows Server-ISO bleek een *Features on Demand / Language Packs*-medium en is terecht **niet** als installatiemedium gebruikt. De juiste evaluatie-installatie-ISO is daarna gedownload. Vergelijking met leverancierhashes is niet uitgevoerd.
- **Hostcapaciteit.** Een momentopname liet zien dat browser- en achtergrondprocessen veel geheugen vasthielden; een geheugenopschoning is geen bewijs van duurzaam lager verbruik. Het startbudget van 16 GB voor vijf VM's blijft **NOT VERIFIED** tot een belastingsmeting.
- **Tweede fysieke host.** Een oudere laptop met 8 GB RAM is als kandidaat voor een Linux-server aangewezen. Formatteren staat op **HOLD** tot schijf-, back-up- en compatibiliteitscontroles zijn gedaan.
- **Windows Server 2025-VM geïnstalleerd** (avondsessie): UEFI, 2 vCPU, 4 GB RAM, 80 GB virtuele NVMe-schijf en bewust **zonder netwerkadapter**. Setup, desktop met Server Manager en VMware Tools-installatie zijn waargenomen.

### Uitkomst

| Onderdeel | Status |
|---|---|
| Bootbaar installatiemedium | PASS (leverancierhash NOT VERIFIED) |
| VM-configuratie en OS-installatie | PASS binnen de getoonde scope |
| Secure Boot in de gast, editie, post-reboot-sessie, baseline-snapshot | PENDING |
| AD DS, DNS, GPO, domeinclient | PLANNED (later uitgevoerd, zie [1 november](2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md)) |

### Lessen

- Controleer eerst wat een ISO-bestand werkelijk is; een bestandsnaam of grootte is geen bewijs van geschiktheid.
- Installeer een nieuwe server eerst zonder netwerk. Koppel pas na een isolatie- en adresontwerp.

*Historische momentopname. Latere logs overschrijven deze uitkomsten niet.*
