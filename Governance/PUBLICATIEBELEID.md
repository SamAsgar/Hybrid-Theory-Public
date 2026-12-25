# Publicatiebeleid | Portfolio-export

**Documentstatus:** **APPROVED — Sam, 02-11-2026**. De goedkeuring betreft het beleid, **niet** de naleving van de publicatiegates.

## Classificatie

| Klasse | Betekenis | Regel |
|---|---|---|
| Public | Algemene techniek, gescopeerde tests, veilige fictieve voorbeelden | Publicatie pas na review |
| Internal | Werkelijke infrastructuurdetails, lokale beheerinformatie en interne documenten | Verwijderen of abstraheren |
| Confidential | Persoonsgegevens, interne risicostrategie en private projectdetails | Niet publiceren |
| Secret | Tokens, wachtwoorden, sleutels en herstelgeheimen | Nooit in repository opnemen; bij blootstelling roteren |

## Sanitisatie

1. Houd echte beheer-IP's, MAC-adressen, IPv6 link-local identifiers, domeinnamen, lokale gebruikerspaden, tokens en persoonlijke metadata uit publicatie.
2. Gebruik goedgekeurde neutrale aliassen en maak geen mapping tussen echte identifiers en die aliassen bekend.
3. Bewerk beelden in de uiteindelijke pixels met onomkeerbare afscherming; verwijder onnodige metadata.
4. Controleer ook browserbalken, shellprompts, screenshots, diagrammen, commitmetadata, issuecomments en bijlagen.
5. Bewaar historische, gescopeerde testuitslagen eerlijk: een configuratiescreenshot maakt geen component `VERIFIED` zonder relevante test.

## Publicatiegates

- Duidelijk manifest van exportbestanden en uitgesloten bronnen.
- Gerichte secret- en identifierscans voor alle bytes.
- Individuele beeldinspectie en metadatareview.
- Werkende relatieve en externe links, geen private repositoryverwijzingen.
- Een **schone, onafhankelijke Git-geschiedenis** zonder historische gevoelige commits.
- Expliciet eigenaar-PASS vóór wijziging naar PUBLIC; daarna controle als anonieme bezoeker.

## Uitgangspunten publieke afleiding (stand 25 december 2026)

1. **Private bron is canoniek.** Deze repository is een selectieve, gesaneerde afleiding. Bij verschil geldt de private engineeringbron; publieke tekst wordt aangepast, niet andersom.
2. **Synthetische adressen (SNA).** Architectuurdocumentatie gebruikt geregistreerde synthetische waarden: intern IPv4 uit `10.84.0.0/16`, internetadressen uit `203.0.113.0/24`, MAC-adressen uit `00:00:5E:00:53:00` t/m `00:00:5E:00:53:FF` en waargenomen IPv6 link-local adressen — afgeleid van de synthetische MAC (`fe80::200:5eff:fe00:53xx`), of een eigen waarde uit `fe80::84:0:53:0/112` zonder `ff:fe` wanneer het werkelijke adres niet van een MAC is afgeleid ([PUB-DEC-005](BESLUITENLOG.md#pub-dec-005)). Een MAC met de vermelding "niet gemeten" hoort bij een interface waarvan de echte MAC niet is vastgelegd. Deze waarden zijn niet de werkelijke labadressering. Volledig fictieve educatieve casussen mogen eigen, duidelijk gemarkeerde voorbeeldadressen gebruiken.
3. **Bewijsbeelden.** Alleen geselecteerde, gesaneerde afgeleide kopieën met technische meerwaarde. Gevoelige waarden worden onomkeerbaar gemaskeerd of vervangen door een aliaslabel; in bewijsbeelden staan geen synthetische adressen. Gewijzigde beelden worden zichtbaar gemarkeerd als **`SANITIZED EVIDENCE`**. Bewijsbeelden blijven als categorie **LOCKED** tot een afzonderlijk eigenaarbesluit ([PUB-DEC-004](BESLUITENLOG.md#pub-dec-004)).
4. **Logs en issues.** Projectlogs en mission-issues zijn nieuwe, gesaneerde samenvattingen, geen kopieën. Comments, bijlagen en interne verwijzingen worden niet overgenomen.
5. **Geen tooling of interne werkwijze.** Interne scripts, workflows, audittooling, interne registers en AI-sessieverwijzingen blijven buiten deze repository.
6. **Status letterlijk.** Status, verdict en scope worden ongewijzigd uit de bron overgenomen. Er worden geen voortgangspercentages, fictieve tests of statuspromoties gepubliceerd.
7. **Review en merge.** Elke publicatie loopt via een pull request met controle op identifiers, links en commitmetadata. Een onafhankelijke audit volgt alleen op besluit van de eigenaar. Mergen gebeurt na afzonderlijke eigenaar-acceptatie; squash merge is de standaard.
8. **Historie.** Er volgt geen history rewrite. Het restrisico dat oudere publieke versies te correleren zijn, is geaccepteerd en blijft **OPEN**. Nieuwe informatielekkage is niet toegestaan.

**GitHub-zichtbaarheid: PUBLIC** (gecontroleerd 05-11-2026). De hierboven goedgekeurde publicatiegates staan echter **OPEN**. De geschiedenis is niet aantoonbaar volledig gescand/opgeschoond, een afgeronde secrets-/identifierscan ontbreekt, pixelredactie en metadatareview van alle binaire bestanden zijn niet afgerond en vier eerdere bewijs-PNG's ontbreken. Dit is **geen EXCEPTION, geen eigenaar-PASS voor publicatie en geen bewijs van veilige vrijgave**.

**Statusgebruik:** [STATUSLEGENDA](STATUSLEGENDA.md).

**Documentstatus:** **APPROVED — Sam, 02-11-2026**.

**Redactie:** Opgesteld met ChatGPT op basis van metingen en besluiten van Sam; op 03-12-2026 aangevuld door Claude Code (uitgangspunten publieke afleiding); op 04-12-2026 aangevuld door GitHub Copilot (PUB-DEC-004: label en LOCKED-status bewijsbeelden).
