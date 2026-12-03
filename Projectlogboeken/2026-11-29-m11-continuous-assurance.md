# Projectlog | 28–29 november 2026
## M11 Compliance Sentinel: continuous assurance op de M04-pilot

**Missiecontext:** M11 Compliance Sentinel (voorheen gepubliceerd als M05) · M04 Network Citadel
**Type:** documentaire en methodische wijziging; geen nieuwe technische tests · **Publicatievorm:** nieuwe gesaneerde samenvatting

### Wat is gedaan

- De technische M04-testregistratie is als bron gekoppeld aan vier assurancepilots: ISO/IEC 27001 + 27002, CIS Controls, NIST CSF en IEC 62443-3-3. De dashboards per kader worden uit dezelfde bronrecords afgeleid, zodat er één waarheid blijft.
- Voor netwerksegmentatie is de mapping gedeeltelijk. Voor end-to-end monitoring is nog geen dekking aangetoond: P2 bevestigt transport, P3/P4 registratie en installatie; P5/P6 stonden toen nog open.
- De F25-functietest (HMI ↔ PLC binnen dezelfde zone) en de mislukte eerste reboot blijven afzonderlijk zichtbaar.
- Op 29 november is de assurance-opzet verfijnd (V1.1). Twee gerichte proeven op een tijdelijke kopie lieten zien dat de controle een gewijzigde status of poortvertaling buiten het dashboard nog niet afving; dat is gecorrigeerd.

### Stand

Alle vier pilots: **review open · hertest vereist**. Na de AC05-firewallwijziging moeten de getroffen isolatieproeven opnieuw worden beoordeeld. Zie [M11-dossier](../Labs/M11-Compliance-Sentinel/README.md#assurancestand--3-december-2026).

### Lessen

- Een assurance-dashboard is alleen betrouwbaar als het uit dezelfde bron komt als de technische tests.
- Test ook de controle zelf: laat bewust een afwijking door en kijk of die wordt gezien.

*De assurancetooling en interne registers blijven privé.*
