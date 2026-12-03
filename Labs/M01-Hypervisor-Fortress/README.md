# M01 — Hypervisor Fortress | Gesaneerde bewijsvoering

**Project:** Hybrid-Theory (publieke repository)  
**Missie:** M01 Hypervisor Fortress  
**Periode van de evidence:** 31 oktober t/m 15 november 2026  
**Evidence:** **46 gepubliceerde gesaneerde PNG-afgeleiden** (82 geregistreerd)  
**Status:** technische review en eigenaar-review **PENDING**; geen volledige M01-PASS geclaimd  
**Classificatie:** PUBLIC · gesaneerde afgeleiden · de originelen blijven uitsluitend privé

> Dit is een gecontroleerde, gesaneerde migratie van de private M01-bewijsset. Elk beeld is onomkeerbaar pixelgemaskeerd. Weggehaald zijn: hostname en apparaat-, product- en serienummers, accountnamen en e-mailadressen, lokale gebruikerspaden en persoonlijke mapnamen, VM-namen en -paden, uniek identificerende delen van de hypervisorconfiguratie (`.vmx`: MAC-, UUID- en pad-sleutels, cpuid-maskerwaarden), Windows-versie- en buildreeksen in terminaluitvoer, en de standaard-inloggegevens in de loginbanner van de Wazuh-VM. Zie het [saneringsrapport](M01-SANITIZATION-REPORT.md).

## Missiestatus en Foundation V1.0 · 3 december 2026

**Mission issue:** [#42](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/42) · **Mission Progress Log:** PLANNED · NOT BASELINED · [Mission Dashboard](../README.md) · [Mastertestmatrix](../MASTER-TEST-MATRIX.csv)

**Doel.** Stabiele, beveiligde virtualisatie op de labhost. **Afhankelijkheden:** het capaciteitsbewijs per VM-combinatie gaat vooraf aan de M06-range en latere SIEM-uitbreiding; M04 hergebruikt de gastisolatie; M02 levert de onafhankelijke back-up. De evidence hieronder (31 oktober–15 november) is eerder werk en geen acceptatie van een Foundation-criterium.

### Acceptatiecriteria

**Doelversie V1.0 · kandidaatontwerp · PLANNED · NOT BASELINED.** De eigenaar stelt baseline b1 afzonderlijk vast. Geen criterium is formeel geaccepteerd. KO = knock-out-criterium.

| AC | Klasse | Domein | Criterium | Stand |
|---|---|---|---|---|
| M01-AC01 · Capaciteitsbudget | Regulier | Capaciteit | Meet CPU, fysiek RAM en vrije opslag bij de vooraf vastgelegde VM-combinatie. Leg per combinatie maximum, veiligheidsreserve en afbreekgrens vooraf vast. Alle meetpunten binnen budget; anders afhankelijke proef geblokkeerd. | Nog geen geregistreerde test |
| M01-AC02 · Gastnetwerk en isolatie | KO | Netwerksegmentatie | Alle NIC's van de geselecteerde VM's stemmen overeen met het vastgelegde netwerkontwerp. Negatieve proeven naar host-LAN en internet leveren nul ongeautoriseerde verbindingen. Positief beheer alleen via de aangewezen route. | Nog geen geregistreerde test |
| M01-AC03 · Hardening en gastintegratie | KO | Hardening | Benoemd beheeraccount en beoordeeld patchniveau. Controleer per gast shared folders, clipboard en drag-and-drop tegen goedgekeurd beleid én toets de afgesproken blokkade functioneel. | Nog geen geregistreerde test |
| M01-AC05 · Checkpoint en herstart | Regulier | Herstel | Herstel één afgebakende VM naar haar checkpoint; bewijs afgesproken functie. Herstart host gecontroleerd; kritieke VM's starten in afgesproken volgorde en alle services slagen. | Nog geen geregistreerde test |

**Releasegrens — V2 en later:** Clusters, HA, resource-optimalisatie en complexere virtualisatie.

Alle criteria staan ook als AC-rij in de [mastertestmatrix](../MASTER-TEST-MATRIX.csv). Voor release gelden een gemeenschappelijke V1-gate en een eigenaarbesluit. Voortgang volgt pas uit een vastgestelde baseline en verificatie; er worden geen percentages gepubliceerd.

### Security controls

| Soort | Inhoud |
|---|---|
| Geïmplementeerd, deels getest | Lokale beheerpoort van de hypervisor alleen op loopback (HV-02, PASS binnen filterscope); gedeelde mappen uit voor een deel van de VM's; hostintegriteitscontrole |
| Uitzondering | Clipboard/gastintegratie voor de Windows-client en DC als expliciete EXCEPTION |
| Gepland | Capaciteitsbudget per VM-combinatie; NIC-controle tegen het netwerkontwerp met negatieve proeven; checkpoint- en herstartproef |

### Lessons learned

- Een snapshot op dezelfde hostschijf is geen onafhankelijke back-up; herstel hoort bij M02.
- Capaciteit moet per VM-combinatie worden gemeten; een geheugenopschoning is geen duurzame capaciteitswinst.

## Bestanden

| Bestand | Functie |
|---|---|
| [EVIDENCE-INDEX.md](EVIDENCE-INDEX.md) | **82 screenshotbeschrijvingen**, per datum en gekoppeld aan HV-controls; FAIL, ERROR en PENDING blijven behouden |
| [GAP-ANALYSE.md](GAP-ANALYSE.md) | Voorlopige assessment per control en de nog ontbrekende M01-controles |
| [MANIFEST_SHA256.txt](MANIFEST_SHA256.txt) | SHA-256 van alle 82 **gepubliceerde afgeleiden** |
| [M01-SANITIZATION-REPORT.md](M01-SANITIZATION-REPORT.md) | Werkwijze, maskeringen, uitsluitingen en restrisico's |
| [M01-Bewijsvoering/](M01-Bewijsvoering/) | De 46 gepubliceerde gesaneerde PNG's (oorspronkelijke bestandsnamen = opnamedatum en -tijd) |

## Methode en kwaliteitsgrenzen

1. Selectie en beschrijvingen zijn eerder opgesteld met hulp van AI-assistenten (Claude, ChatGPT), deels op basis van OCR en deels visueel bevestigd. Voor deze publicatie is elk beeld opnieuw afzonderlijk bekeken op gevoelige inhoud.
2. De opnamedatum is afgeleid uit de bestandsnaam, **niet** uit een onafhankelijke tijdbron.
3. Het onderscheid **CONFIG / TROUBLESHOOT / ERROR / FIX / TEST / PASS / FAIL / PENDING** blijft behouden. Een instellingenscherm bewijst geen functionele test.
4. De publicatie verandert geen M01-acceptatiestatus.

## Technische evidencesamenvatting

| Onderwerp | Concrete waarneming en bewijsbeperking |
|---|---|
| HV-01 host en updates | Hostinventaris en Windows Update getoond. Bewijs voor blijvend actuele patches en voor de VMware-versie is onvoldoende. Op 11 november staat een beveiligingsupdate open. |
| HV-02 beheerpoort | Filter op VMware-processen toont alleen `127.0.0.1:912` (vmware-authd); **PASS uitsluitend binnen die beperkte filterscope** |
| HV-03 netwerkgrenzen | **Geen M01-eigen integrale segmentatie-PASS**; zie [M04](../M04-Network-Citadel/) afzonderlijk |
| HV-04 gedeelde mappen en guest isolation | Shared Folders Disabled en een voor/na-configuratie voor enkele VM's, niet voor alle. Windows Client en DC met **expliciete uitzondering** |
| Hostintegriteit (11 nov.) | `sfc` zonder schendingen, maar **DISM-vervolgcontrole blijft 'repairable'** ondanks een eerdere geslaagde RestoreHealth-melding |
| Herstelbaarheid | Snapshot op de DC aanwezig, maar **geen geslaagde restore**. De Wazuh-kopie staat op dezelfde hostschijf en is geen onafhankelijke back-up. |

## Integriteit

De gepubliceerde PNG's zijn afgeleiden, geen originelen. De hashes in [MANIFEST_SHA256.txt](MANIFEST_SHA256.txt) horen bij deze publieke bestanden. Hashes van de private originelen worden bewust niet gepubliceerd. Controle vanuit `Labs/`:

```bash
sha256sum -c M01-Hypervisor-Fortress/MANIFEST_SHA256.txt
```

**Geen geclaimde volledige M01-PASS.** Zie de [GAP-analyse](GAP-ANALYSE.md) en de [statuslegenda](../../Governance/STATUSLEGENDA.md).
