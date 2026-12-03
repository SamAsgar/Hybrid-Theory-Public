# Projectlog | 30 november–1 december 2026
## M04 · AC05 P5-B t/m P5-E: sleutelrotatie, agentverbinding en gezondheid

**Missiecontext:** M04 Network Citadel · AC05 geauthenticeerde OT-telemetrie
**Type:** gecontroleerde activatie en regressie · **Publicatievorm:** nieuwe gesaneerde samenvatting; evidence blijft lokaal privé en is nog niet gereviewd

### Besluit vooraf

Aanvullende verificatie van de ondertekende pakketindex lukte niet vanuit het afgeschermde LAB-segment. De eigenaar liet die controle vervallen als activatievoorwaarde voor deze labintegratie. Dit is **geen** authenticiteits-PASS.

### Uitgevoerd

| Fase | Uitvoering | Uitkomst |
|---|---|---|
| Dashboardpad | De bestaande bronbeperkte beheerforward naar het SIEM-dashboard bijgewerkt naar het actuele SIEM-adres | Positieve bereikbaarheid scoped PASS; negatieve test open |
| P5-B sleutel | Uit voorzorg de eerste registratie ingetrokken en een nieuwe agentregistratie met nieuwe sleutel aangemaakt (sleutelrotatie); sleutel lokaal geïmporteerd, zonder schermafbeelding of log van de sleutel | Import scoped PASS |
| P5-C activatie | Agent gestart. De manager meldde herhaalde authenticatiefouten | FAIL op dat meetmoment |
| Diagnose | Vergelijking van hashes van de sleutelregel aan beide kanten (geen sleutelwaarden) toonde een mismatch: een fout bij handmatige overdracht | Root cause gevonden |
| Herstel | Agent gestopt. Via een tijdelijke, bronbeperkte beheerroute de juiste sleutel opnieuw geïmporteerd; hashes kwamen overeen | PASS |
| P5-D verbinding | Agent *active* op de manager-CLI en in het dashboard | Geauthenticeerde verbinding scoped PASS |
| P5-E persistentie | Autostart ingeschakeld; reboot niet uitgevoerd | Configured |
| P5-E resources | RAM-gebruik +98 MiB t.o.v. de baseline (niet exclusief aan de agent toe te schrijven); geen swap; schijf onveranderd | Scoped PASS |
| P5-E regressie | HMI-START/STOP met PLC-readback werkte; OpenPLC-runtime actief | Functioneel scoped PASS |
| Eindlog agent | FIM-scan, configuratiebeoordeling en inventarisatie gestart; geen nieuwe authenticatiefouten | Observatie |

De agentpoort TCP/1514 is niet gewijzigd. De tijdelijke beheerroute blijft tot de M04-eindevaluatie en krijgt dan een negatieve test en beoordeling.

### Status

- **Testregistratie:** M04-AC05-P5 staat in de [mastertestmatrix](../Labs/MASTER-TEST-MATRIX.csv) nog op **PENDING**. Bewijsimport, review en formele registratie volgen; dit log promoveert die status niet.
- **Open:** P6 (gecontroleerde FIM-wijziging van bron tot dashboard met rollback), reboottest, integrale AC05.
- Geen nieuwe firewall-, route- of adreswijziging buiten de genoemde beheerroute.

### Lessen

- Een TCP-verbinding of registratie bewijst geen authenticatie: controleer beide kanten.
- Vergelijk geheimen via hashes, nooit via de waarde zelf.
- Roteer een sleutel bij twijfel over blootstelling in plaats van die te blijven gebruiken.
