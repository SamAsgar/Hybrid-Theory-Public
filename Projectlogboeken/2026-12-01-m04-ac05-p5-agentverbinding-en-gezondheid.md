# Projectlog | 30 november–1 december 2026
## M04 · AC05 P5-B t/m P5-E: agentregistratie, agentverbinding en gezondheid

**Missiecontext:** M04 Network Citadel · AC05 geauthenticeerde OT-telemetrie
**Type:** gecontroleerde activatie en regressie · **Publicatievorm:** nieuwe gesaneerde samenvatting; evidence blijft lokaal privé en is nog niet gereviewd

### Uitgevoerd

| Fase | Uitvoering | Uitkomst |
|---|---|---|
| P5-B sleutel | Agentregistratie met agentsleutel op de manager; sleutel lokaal geïmporteerd, zonder schermafbeelding of log van de sleutel | Import scoped PASS |
| P5-C activatie | Agent gestart. De manager meldde herhaalde authenticatiefouten | FAIL op dat meetmoment |
| Diagnose | Vergelijking van hashes van de sleutelregel aan beide kanten (geen sleutelwaarden) toonde een mismatch: een fout bij handmatige overdracht | Root cause gevonden |
| Herstel | Agent gestopt en de juiste sleutel opnieuw geïmporteerd; hashes kwamen overeen | PASS |
| P5-D verbinding | Agent *active* op de manager-CLI en in het dashboard | Geauthenticeerde verbinding scoped PASS |
| P5-E persistentie | Autostart ingeschakeld; reboot niet uitgevoerd | **CONFIGURED**; persistentie na reboot niet bevestigd |
| P5-E resources | RAM-gebruik +98 MiB t.o.v. de baseline (niet exclusief aan de agent toe te schrijven); geen swap; schijf onveranderd | Scoped PASS |
| P5-E regressie | HMI-START/STOP met PLC-readback werkte; OpenPLC-runtime actief | Functioneel scoped PASS |
| Eindlog agent | FIM-scan, configuratiebeoordeling en inventarisatie gestart; geen nieuwe authenticatiefouten | Observatie |

De agentpoort TCP/1514 is niet gewijzigd.

### Status

- **Testregistratie:** M04-AC05-P5 staat in de [mastertestmatrix](../Labs/MASTER-TEST-MATRIX.csv) nog op **PENDING**. Bewijsimport, review en formele registratie volgen; dit log promoveert die status niet. *Aanvulling 8 december 2026:* twee [gesaneerde afgeleide screenshots](../Labs/M04-Network-Citadel/M04-Bewijsvoering/24_EXT_AC05_P5_agent_health/README.md) zijn gepubliceerd; de status blijft PENDING.
- **Open:** bewijsreview, P6 (gecontroleerde FIM-wijziging van bron tot dashboard met rollback), reboottest voor de autostart, integrale AC05.

### Lessen

- Een TCP-verbinding of registratie bewijst geen authenticatie: controleer beide kanten.
- Vergelijk geheimen via hashes, nooit via de waarde zelf.
