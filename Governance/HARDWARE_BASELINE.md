# Hardware- en systeemstatus | Publieke baseline

**Bronmoment:** technische stand tot en met 1 november 2026.  
**Classificatie:** gesaneerde inventaris; geen privé-infrastructuuridentificatoren.

| Component | Hardware/rol | Aangetoonde status | Open |
|---|---|---|---|
| Windows-host | 32 GB RAM, VMware Workstation | Host en Workstation **IMPLEMENTED**, gerichte M01-instellingen **PASS + EXCEPTION** | Capaciteits- en isolatievalidatie bij verdere uitbreiding |
| pfSense CE 2.9.0 | Virtuele firewall, LAB DHCP en routering | **IMPLEMENTED**, Kea DHCP/gerichte gatewaytests **PASS** | Full-scope segmentatie, IPv6, bredere ruleset |
| Ubuntu Server 24.04 LTS | Linux VM met Cockpit | **IMPLEMENTED**, eerdere toegang en enkele services **PASS** | Meer uitgebreide services/restore |
| GNS3 VM/Desktop + Wireshark | Eenvoudig VPCS-netwerklab | **IMPLEMENTED**, ARP/ICMP/capture **PASS** | Grotere topologie, tijdbron en uitgebreide dataplane-review |
| Windows Server 2025 | Virtuele AD-domain controller | Forest/DC, DNS en SRV **PASS** binnen scope | Replicatie, hardening, off-host restore |
| Windows 11 Enterprise Evaluation | Domeinclient en beheertest | OS/VMware Tools, LAB-verbinding, domain join en één GPO **PASS** binnen scope | Volledige IAM-/securityvalidatie |
| Tweede fysieke Linux-host | Back-up/recovery | **PLANNED** | Installatie en echte hersteltest |
| Microsoft Azure / Azure Arc | Hybride identiteit en beheer | **PLANNED** | Cloudbudget, toegang en deployment |

## Grenzen van het bewijs

De aanwezigheid van een snapshot bewijst geen onafhankelijke back-up of succesvolle restore. Een specifiek toegestane netwerkstroom bewijst niet dat elke andere stroom geblokkeerd is. Een AI-review is geen vervanging van een reproduceerbaar technisch testresultaat.

**Lab 01 (M01): IN PROGRESS.** Gerichte deelcontrols PASS met één geaccepteerde EXCEPTION; geen volledige labacceptatie.  
**Lab 02 (M02): PENDING.** Onafhankelijke back-up en daadwerkelijke restore niet aangetoond.  
**[CAT/ACE v0.4](CAT_ACE_v0.4.md):** huidig experimenteel **Audit / Cost / Efficiency**-onderzoeksmodel (**intern/extern/hybride**), **NOT VALIDATED**. Eventuele resource- en herstelkosten zijn nog geen bewezen efficiëntiewinst; gerichte hertest blijft vereist.

**Laatst gedocumenteerde pfSense-egress (1 november):** tijdelijke, brede IPv4 **ALLOW Any** voor uitsluitend de betreffende Windows 11-testclient, onder de bestaande RFC1918-blockregel, bedoeld voor internet/activatie. **Geen definitieve egress-hardening; actuele live-regelstatus niet opnieuw gecontroleerd.** Zie [Windows/pfSense-sessielog](../Projectlogboeken/2026-11-01-windows-client-pfsense-windows-server-ad-ds.md). 

**Statusgebruik:** [statuslegenda](STATUSLEGENDA.md).

Zie [actuele engineeringroadmap](../Projectlogboeken/ROADMAP.md), [AD-basisrapport](../Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md) en [M01-deelreview](../Projectlogboeken/2026-11-01-hypervisor-fortress-deelreview.md).

## Aanvulling 4 november 2026 | FUXA-hardwarebewijs

De FUXA OT/HMI-VM is in VMware vastgelegd met **2 GB RAM, 2 processors, 20 GB SCSI-schijf** en netwerkadapter **Custom (VMnet8)**. De VM was uitgeschakeld; een lokaal ISO-pad is gesaneerd. [Screenshot](../Labs/VMware/08-FUXA-VMware-Inventory-Sanitized.png). **CAPTURED** voor de hardwarewaarden, niet voor IT/OT-isolatie of runtime-functionaliteit.

## AC05 componentdelta · 27 november 2026

**P3/P4 TESTED / scoped PASS:** één HMI-agent is op de Wazuh-manager geregistreerd en offline vanaf een read-only ISO geïnstalleerd. De pakketstatus is installed; de agentservice is inactive. Sleutelimport, actieve verbinding, eventingestie en FIM blijven **PENDING**. AC05 integraal **PENDING**. Wazuh-agent 4.14.9-1 op Ubuntu 24.04 LTS (AMD64); runtimebelasting en applicatieregressie nog niet getoetst. [Gesaneerde registratie](../Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md).

**Aanvulling 30 november–1 december (P5):** de SIEM-manager draait op het besturingssysteem van de officiële OVA-basis (Amazon Linux 2023), niet op Ubuntu; de HMI-agent draait op Ubuntu 24.04.5 LTS. Volgens het gedateerde log is de agent na herstel van een sleutelmismatch geauthenticeerd verbonden; RAM-gebruik op de HMI +98 MiB t.o.v. de baseline (niet exclusief aan de agent toe te schrijven). Formele registratie van P5, P6 (FIM) en AC05 integraal blijven **PENDING**. [P5-A](../Projectlogboeken/2026-11-30-m04-ac05-p5a-preflight-agentconfiguratie.md) · [P5-B–E](../Projectlogboeken/2026-12-01-m04-ac05-p5-agentverbinding-en-gezondheid.md).

## Aanvullende cloud-GPU-omgeving · 10–13 december 2026

Naast de cloud-GPU-VM van 7–8 december is een tweede, afzonderlijke cloud-GPU-container gebruikt voor M05 en M07. GPU-detectie en modelberekeningen zijn **TESTED (scoped PASS gerapporteerd)**. De omgeving is in deze periode opnieuw opgebouwd en geldt niet als vaste hardwarebaseline. Er is geen koppeling met de lokale IT/OT-omgeving aangetoond. [Logs](../Projectlogboeken/README.md)
