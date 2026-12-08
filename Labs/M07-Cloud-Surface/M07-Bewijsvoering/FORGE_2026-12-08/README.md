# M07 FORGE · 8 december 2026 · GPU-runtime en eerste inferentie

**Vijf gesaneerde screenshots.** Selectie uit de private reeks van 8 december (17 opnamen).

[M07](../../README.md) · [Sessielog 8 december](../../../../Projectlogboeken/2026-12-08-m05-m07-ai-runtime.md) · [CSV-manifest](M07-EVIDENCE-FORGE-2026-12-08.csv) · [SHA-256](SHA256SUMS.txt) · [Saneringsrapport](M07-FORGE-2026-12-08-SANITIZATION-REPORT.md)

GPU-detectie, de grafische sessie via een versleutelde tunnel en tekstgeneratie zijn **TESTED (scoped PASS gerapporteerd)**. De decode-rates komen uit verschillende prompts en cachecondities en vormen geen benchmark. Cross-mission met [M05 AI Cadence](../../../M05-AI-Cadence/README.md). Geen formele AC-acceptatie; M07-AC01 t/m AC06 en M05-AC00 blijven ongewijzigd. De beelden tonen de beheer- en runtimelaag binnen de guest. Portal-, account-, netwerk- en kostenweergaven zijn niet gepubliceerd.

### M05M07-20261208-009 · nvidia-smi na driverinstallatie

**Beeld 01 · FORGE · TEST.** Na installatie van het serverdriverpakket toont nvidia-smi driver 580.196.07 en een T4 met 16384 MiB. De CUDA-drivercompatibiliteit is 13.0 en er is 0 MiB in gebruik. Geen bewijs van een CUDA-toolkitinstallatie of inferentie.

![M05M07-20261208-009 · nvidia-smi na driverinstallatie](01-forge-nvidia-smi-driver-580.png)

### M05M07-20261208-010 · XRDP luistert alleen op loopback

**Beeld 02 · FORGE · CONFIG.** Na de XFCE/XRDP-configuratie is xrdp actief en luistert het alleen op 127.0.0.1:3389. Toegang loopt dus via een SSH-tunnel. Het beeld meldt dat het accountwachtwoord is bijgewerkt (de waarde is niet zichtbaar). De guest heeft 27 GiB RAM en 119 GiB vrije rootruimte. In dit beeld is geen aanmelding zichtbaar. Er is geen externe negatieve toegangsproef.

![M05M07-20261208-010 · XRDP luistert alleen op loopback](02-forge-xrdp-alleen-loopback.png)

### M05M07-20261208-013 · Ollama actief op loopback

**Beeld 03 · FORGE · TEST.** Ollama 0.40.21 is actief en luistert op 127.0.0.1:11434. De T4 gebruikt 0 van 16384 MiB, bij 39 °C en 26 W. Er is geen model geladen en geen externe bereikbaarheidstest uitgevoerd.

![M05M07-20261208-013 · Ollama actief op loopback](03-forge-ollama-actief-loopback.png)

### M05M07-20261208-015 · Runtimeconfiguratie via systemd drop-in

**Beeld 04 · FORGE · CONFIG.** Een systemd drop-in stelt een context van 8K, één parallelle aanvraag, één geladen model, Flash Attention en een q8_0-KV-cache in. Na de herstart is de service actief. Dat de parameters ook werkelijk worden toegepast, is nog niet aangetoond.

![M05M07-20261208-015 · Runtimeconfiguratie via systemd drop-in](04-forge-model-en-runtimeconfiguratie.png)

### M05M07-20261208-016 · Eerste inferentie met tokens per seconde

**Beeld 05 · FORGE · TEST.** De eerste interactieve opdracht levert een antwoord met 980 outputtokens bij 33.38 tokens/s. De promptverwerking telt 123 inputtokens bij 2.90 tokens/s; de totale duur is 71.76 s. Geen benchmark. GPU-residentie is in dit beeld niet gemeten. Een zelfbeschrijving van het model bewijst geen tooltoegang.

![M05M07-20261208-016 · Eerste inferentie met tokens per seconde](05-forge-eerste-inferentie-tokens-per-seconde.png)
