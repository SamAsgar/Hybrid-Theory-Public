# Projectlog | 3–4 november 2026
## Wazuh SIEM: deployment, troubleshooting en schijfherstel

**Missiecontext:** M04 Network Citadel (AC05-voorbereiding) · M01 Hypervisor Fortress (capaciteit)
**Type:** deployment- en herstellog · **Publicatievorm:** nieuwe gesaneerde samenvatting; originele screenshots blijven privé

### Doel

Een Wazuh all-in-one SIEM (4.14.9, OVA) in het afgeschermde LAB-segment uitrollen, LAB-connectiviteit via pfSense-DHCP aantonen, beheertoegang beperken en het dashboard valideren.

### Tijdlijn en oorzaken

| Stap | Waarneming | Uitkomst |
|---|---|---|
| OVA en VM | Officiële OVA; checksum door de eigenaar vergeleken. 4 vCPU, 8 GB RAM, 50 GB schijf | Configured |
| Bootfout op AMD-host | De gast schakelde de CPU uit. Na back-up van de VM-configuratie is de officiële compatibiliteitsworkaround toegepast | PASS na hertest |
| Geen IPv4-adres | Configuratie in de gast klopte; pfSense, de DHCP-server, stond uit | Root cause gevonden; lease na start pfSense, gateway 4/4 PASS |
| Diensten | Manager, indexer en dashboard *active*; dashboard luistert op TLS | PASS voor de getoonde checks |
| Beheertoegang | Gerichte, bronbeperkte beheerforward naar het dashboard | Positieve login PASS; negatieve test open |
| Write-blokkade | Indexer meldde *flood-stage watermark*: de rootpartitie was kleiner dan de virtuele schijf | Diagnose |
| GPT en partitie | Secundaire GPT-header gerepareerd; rootpartitie vergroot | PASS; bestandssysteemgroei niet apart aangetoond (PENDING) |
| Eindcontrole | Dashboard laadt zonder indexfout; 0 agents | PASS voor UI-bereikbaarheid |

Een kopie van de VM-map is gemaakt, maar **zonder geverifieerde restore of integriteitscontrole**.

### Open punten (toen)

Indexer-clusterhealth, beheerhardening, negatieve test van de beheerforward, hersteltest van de kopie, agents en een gecontroleerde FIM-detectie. De agentintegratie volgde in AC05 (P1–P6).

### Lessen

- Controleer eerst afhankelijkheden (draait de DHCP-server?) voordat je de gast gaat debuggen.
- Een virtuele schijf vergroten is niet hetzelfde als een vergroot bestandssysteem: controleer elke laag.
- Een gekopieerde VM-map is pas een back-up na een geslaagde restore.
