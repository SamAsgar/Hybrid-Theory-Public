# Projectlog | 30 november 2026
## M04 · AC05 P5-A: preflight en agentconfiguratie

**Missiecontext:** M04 Network Citadel · AC05 geauthenticeerde OT-telemetrie
**Type:** gecontroleerde configuratiewijziging · **Publicatievorm:** nieuwe gesaneerde samenvatting; evidence blijft lokaal privé

### Uitgangssituatie

De SIEM-agent op de HMI (Ubuntu 24.04.5) was na P4 geïnstalleerd maar inactief. Een resourcebaseline is vóór activatie vastgelegd (circa 0,5 van 1,9 GiB RAM in gebruik, geen swap, root 68 % bezet). Dit is een momentopname, geen capaciteitstest.

### Uitgevoerd

| Stap | Uitvoering | Uitkomst |
|---|---|---|
| A.1 Uitgangsstand | Clientsectie van de agentconfiguratie read-only bekeken | Scoped PASS |
| A.2 Rollback | Configuratieback-up met gelijke SHA-256 als het origineel | Scoped PASS; restore niet uitgevoerd |
| A.3 Configuratie | Managerendpoint gezet op de bestaande agentpoort TCP/1514; automatische enrollment uitgeschakeld | Scoped PASS |
| A.4 Validatie | Native configuratievalidator zonder fouten (exitcode 0) | Scoped PASS |
| A.6 Managerstatus | Vier managerdiensten actief; de HMI-agent staat geregistreerd als *never connected* | Scoped PASS |

Correctie: de manager draait op Amazon Linux 2023 (de OVA-basis), niet op Ubuntu. De [hardwarebaseline](../Governance/HARDWARE_BASELINE.md) is daarop aangepast.

### Stoppunt

Geen sleutelimport, geen agentstart, geen nieuwe firewallregel. Activatie volgde als afzonderlijke stap: zie [P5-B t/m P5-E](2026-12-01-m04-ac05-p5-agentverbinding-en-gezondheid.md).

### Les

Leg vóór een activatie een rollbackpunt en een resourcebaseline vast; dan zijn regressie en terugdraaien meetbaar.
