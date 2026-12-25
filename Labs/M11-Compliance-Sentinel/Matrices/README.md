# Matrices

**Publieke uitleg.** Een crosswalk laat zien hoe één technische maatregel aansluit op requirements uit verschillende kaders. Zo hoeft dezelfde segmentatieproef niet per kader opnieuw te worden beoordeeld, en blijft zichtbaar waar een mapping maar gedeeltelijk dekt. De werkmatrices zijn interne assurance-tooling en blijven privé (niet publiek). Dat geldt ook voor de configuratiebronnenmatrix.

## Crosswalk M04-pilot (publieke samenvatting)

| Beheersdoel | Kader en requirement | Mapping | Waarom niet volledig |
|---|---|---|---|
| Toegestane zonegrenzen voor OT-verkeer handhaven | ISO/IEC 27001:2022 A.8.22 | PARTIAL | Geteste stromen zijn afgebakend; overige zones en de actuele werking na de firewallwijziging vragen beoordeling. |
| idem | CIS Controls 8.1 · 12.2 | PARTIAL | idem; het netwerkontwerp is niet organisatiebreed beoordeeld. |
| idem | NIST CSF 2.0 · PR.IR-01 | PARTIAL | idem |
| idem | IEC 62443-3-3 · SR 5.1 | PARTIAL | idem; de zonegrens is niet volledig getoetst. |
| Gebeurtenissen van de OT-agent correleren tot in de SIEM | NIST CSF 2.0 · DE.CM-09 | NONE | Transportproef aanwezig. Registratie van agentauthenticatie (P5) staat op PENDING en eventcorrelatie (P6) staat op PENDING tot de bewijsreview. |

**Mappingschaal:** FULL (requirement volledig gedekt door aangetoonde werking), PARTIAL (deels gedekt, met benoemde gap), NONE (geen dekkend bewijs). Een mapping is een onderzoeksinterpretatie, geen conformiteitsuitspraak.

**Les.** Eén geslaagde proef kan in vier kaders tegelijk als bewijs worden opgevoerd. Valt die proef weg, bijvoorbeeld na een configuratiewijziging, dan vervalt de onderbouwing in alle vier tegelijk. Dat is een gedeelde afhankelijkheid in de zin van [05.7 Systemic Risk](../Research/Methodiek/05.7_Systemic_Risk/README.md).

Bronverdicts: [mastertestmatrix](../../MASTER-TEST-MATRIX.csv). Per kader: [ISO/IEC 27001](../Frameworks/ISO-27001/README.md) · [CIS Controls](../Frameworks/CIS-Controls/README.md) · [NIST CSF](../Frameworks/NIST-CSF/README.md) · [IEC 62443](../Frameworks/IEC-62443/README.md).
