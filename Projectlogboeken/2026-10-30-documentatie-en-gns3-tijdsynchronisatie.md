# Projectlog | 29–30 oktober 2026
## Documentatiestructuur en GNS3-tijdsynchronisatie

**Missiecontext:** projectbreed · M04 Network Citadel (GNS3-simulatie)
**Type:** documentatie en technische opvolging · **Publicatievorm:** nieuwe gesaneerde samenvatting

### Wat is gedaan

- De hoofd-README is ingekort tot een compacte portfoliopagina met twee diagrammen: de labomgeving en de engineeringmethodiek. Het verschil tussen geïnstalleerd, getest en gepland is zichtbaar gemaakt. Er is geen claim van volledige netwerkisolatie of werkende AD-/Azure-integratie gedaan.
- De Azure Arc-richting is vastgelegd als **PLANNED**, met de domeincontroller als eerste beoogde onboardingserver na geschiktheids-, veiligheids- en kostencontrole.
- Een tijdsynchronisatieprobleem in de GNS3-omgeving is verder onderzocht. Er is geen oorzaak of oplossing bevestigd.

### Uitkomst

| Onderdeel | Status |
|---|---|
| Documentatiewijzigingen | PASS |
| GNS3-tijdsynchronisatie | **PARKED** |

**Heropeningstrigger:** onbetrouwbare tijdstempels die captures, logging, certificaten of correlatie tussen systemen verstoren, of een test die gesynchroniseerde tijd vereist. Eerste controle dan: host- en gasttijd, tijdzone en synchronisatiebron vergelijken.

### Les

Leg een niet-opgelost probleem vast met een concrete heropeningstrigger in plaats van door te troubleshooten zonder meerwaarde voor de volgende labstap.
