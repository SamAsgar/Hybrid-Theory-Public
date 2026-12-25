# M04 fase 24 · AC05 P5 agentverbinding en gezondheid

Synthetische adressen staan alleen in deze tekst, naast de officiële alias. De beelden tonen aliaslabels of maskers ([adresplan](../../../../Architectuur/README.md#12-synthetisch-adresplan-sna)).

**1 december 2026 · twee gesaneerde screenshots.** Selectie uit de private P5-reeks (43 opnamen, één video). Beelden met sleutel- of credentialcontext zijn niet gepubliceerd.

[Missiedossier](../../README.md) · [Galerij per fase](../../M04-GALERIJ.md) · [Sessielog 1 december](../../../../Projectlogboeken/2026-12-01-m04-ac05-p5-agentverbinding-en-gezondheid.md) · [CSV-manifest](M04-EVIDENCE-PHASE24.csv) · [SHA-256](SHA256SUMS.txt) · [Saneringsrapport](M04-PHASE24-SANITIZATION-REPORT.md)

Volgens het sessielog is de agent geauthenticeerd verbonden en gezond: **TESTED / scoped PASS**. M04-AC05-P5 staat in de mastertestmatrix nog op **PENDING**; deze beelden promoveren die status niet. P6 (FIM van bron tot dashboard), de reboottest voor de autostart en de integrale AC05 staan open.

### AC05-P5-036 · Wazuh-manager: agent FUXA01 actief

**Beeld 01 · AC05-P5 · TEST.** Op de Wazuh-manager toont `agent_control -l` de manager zelf (000, Active/Local op loopback) en agent 002 voor de HMI FUXA01 (FUXA01_OT_IP, synthetisch `10.84.70.24`) met status Active. Momentopname van de verbindingsstatus na herstel. Geen bewijs van eventontvangst, FIM of autostart na reboot.

![AC05-P5-036 · Wazuh-manager: agent FUXA01 actief](01-wazuh-agent-control-fuxa01-actief.png)

### AC05-P5-039 · FUXA01: eindgezondheid van de Wazuh-agent

**Beeld 02 · AC05-P5 · LOG.** Het agentlog op FUXA01 toont na herstel: FIM-scan beëindigd, synchronisatie gestart, SCA-scan (CIS Ubuntu) en syscollector afgerond, journal gemonitord en rootcheck beëindigd. In de getoonde regels staat geen nieuwe authenticatiefout. De netstat-portcontrole is overgeslagen omdat netstat ontbreekt. Dit is geen FIM-proef van bron tot dashboard (P6).

![AC05-P5-039 · FUXA01: eindgezondheid van de Wazuh-agent](02-fuxa01-wazuh-agent-eindgezondheid.png)
