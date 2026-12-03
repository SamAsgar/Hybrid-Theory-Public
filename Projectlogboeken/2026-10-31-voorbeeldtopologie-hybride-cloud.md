# Projectlog | 30–31 oktober 2026
## Voorbeeldtopologie, private Linux-services en gratis Azure-basis

**Missiecontext:** M07 Cloud Surface · M04 Network Citadel (GNS3) · M02 Phoenix Recovery
**Type:** architectuurverkenning; **geen installatie, deployment of netwerkwijziging** · **Publicatievorm:** nieuwe gesaneerde samenvatting

### Besproken voorbeeldmodel

| Onderwerp | Conclusie | Status |
|---|---|---|
| Lokale basis | VMware met pfSense, Ubuntu/Cockpit, Windows Server 2025 en een Windows 11-testclient | Bestaand / client PLANNED |
| Private services | Zelf gehoste diensten op Ubuntu (container plus reverse proxy) in een aparte servicezone | PLANNED |
| Azure Arc | Geen extra VM nodig; agent met uitgaand HTTPS. Het bestaande besluit *domeincontroller eerst* blijft gelden; een Linux-first variant is alleen een reviewvoorstel | PLANNED |
| Azure-netwerk | Eén VNet met lege subnetten en NSG's als gratis oefenmateriaal; geen VPN Gateway, firewall, VM's of betaalde monitoring | ONTWERP / NIET GEDEPLOYD |
| GNS3 | Drie subnetten met lichte VPCS-clients; eerst een adresplan zonder overlap | PLANNED |

De adressen en VLAN's in het voorbeeldmodel zijn fictief en niet de werkelijke configuratie. Het [huidige netwerkontwerp](../Architectuur/NETWERKONTWERP.md) is leidend; het voorbeeldmodel staat als [naslag](../Architectuur/VOORBEELDMODEL-HYBRIDE-TOPOLOGIE-AZURE-GRATIS.md).

### Later op 31 oktober

De Windows 11-client is als aparte activiteit geïnstalleerd: [installatielog](2026-10-31-windows11-client-installatie.md).

### Lessen

- Budgetalarmen stoppen kosten niet automatisch; een kostenplafond vraagt eigen controles. Dit is in M07-AC01 opgenomen.
- Een ontwerpdiagram is geen bewijs van werking; houd het gescheiden van de werkelijke topologie.
