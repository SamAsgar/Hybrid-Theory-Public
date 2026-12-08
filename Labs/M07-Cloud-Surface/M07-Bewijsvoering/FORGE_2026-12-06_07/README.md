# M07 FORGE · 7 december 2026 · cloud-GPU-host

**Eén gesaneerde screenshot.** Selectie uit de private reeks van 6–7 december (128 opnamen).

[M07](../../README.md) · [Sessielog 7 december](../../../../Projectlogboeken/2026-12-07-m05-m07-cloud-gpu.md) · [CSV-manifest](M07-EVIDENCE-FORGE-2026-12-07.csv) · [SHA-256](SHA256SUMS.txt) · [Saneringsrapport](M07-FORGE-2026-12-07-SANITIZATION-REPORT.md)

De positieve beheerverbinding en de PCI-detectie van de GPU zijn **TESTED (scoped PASS gerapporteerd)**. Cross-mission met [M05 AI Cadence](../../../M05-AI-Cadence/README.md). Geen formele AC-acceptatie; M07-AC01 t/m AC06 en M05-AC00 blijven ongewijzigd. De beelden tonen de beheer- en runtimelaag binnen de guest. Portal-, account-, netwerk- en kostenweergaven zijn niet gepubliceerd.

### M05M07-20261207-127 · Cloud-GPU-host: systeem en PCI-detectie

**Beeld 01 · FORGE · TEST.** De eerste hardwarecontrole via SSH toont 4 vCPU's, 27 GiB RAM, een OS-schijf van 128G, een tijdelijke schijf van 176G en een NVIDIA T4 via lspci. nvidia-smi is op dat moment nog niet geïnstalleerd. Momentopname; geen integrale verificatie. De hostnaam, machine-ID, boot-ID en tabtitel zijn afgedekt.

![M05M07-20261207-127 · Cloud-GPU-host: systeem en PCI-detectie](01-forge-systeem-en-gpu-pci-detectie.png)
