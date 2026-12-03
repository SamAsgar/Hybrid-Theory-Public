# Hybrid-Theory

**Een zelfstandig gebouwd cybersecuritylab voor bedrijfs-IT en industriële besturing (OT).** In dit project onderzoek ik een praktische vraag. Hoe houd je een installatie bedienbaar en beperk je tegelijk welke systemen de besturing kunnen bereiken?

Op één fysieke host heb ik met VMware een bedrijfsnetwerk, een beheeromgeving en een gesimuleerde industriële installatie ingericht. Met Active Directory test ik hoe gebruikers toegang krijgen. Met de pfSense-firewall test ik welk verkeer tussen de netwerken is toegestaan. Per proef leg ik vast wat ik verwacht, wat ik waarneem en welke vragen openblijven.

## Het lab in beeld

[![Overzicht van de labhost, de pfSense-firewall, de beheer-, lab- en OT-netwerken en het afzonderlijke GNS3-testnet](Architectuur/diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-11-27.svg)](Architectuur/diagrammen/HT-TOPOLOGIE-EENVOUDIG-PUBLIC-2026-11-27.svg)

[Gedetailleerde topologie met netwerkzones](Architectuur/diagrammen/HT-ARCHITECTUUR-A1-TOPOLOGIE-PUBLIC-2026-11-27.svg) · [Architectuur en ontwerpkeuzes](Architectuur/README.md)

## Praktijkvoorbeeld · Network Citadel

Een bedieningsscherm (FUXA) stuurt een industriële controller (OpenPLC) aan die een motor simuleert. Nadat ik beide systemen naar het OT-netwerk had verplaatst, testte ik twee dingen die voor een bedrijf tegelijk moeten kloppen:

- **Kan de operator de installatie blijven bedienen?** Na een herstart gaf ik via het scherm een start- en stopcommando. In de controller las ik de bijbehorende statusverandering terug. [Bedieningstest van 19 november](Projectlogboeken/2026-11-19-m04-openplc-autostart-en-ot-regressie.md)
- **Houdt de firewall ongewenste toegang tegen?** pfSense blokkeerde vanaf de beheer-VM drie directe pogingen naar de controller. Vanaf een gesimuleerde WAN-bron bereikten zes SYN-pakketten de firewall op TCP/502 en TCP/8080. Alle zes werden geblokkeerd. De gelijktijdige gefilterde OT-capture bleef leeg. [LAN- en WAN-tests van 21 november](Projectlogboeken/2026-11-21-m04-core-management-segmentatie.md)

## SIEM-koppeling vanuit OT: alleen wat nodig is

Na de vaste adresreservering voor de Wazuh-SIEM heb ik in pfSense één gerichte OT→SIEM-regel ingesteld voor agentcommunicatie op TCP/1514. De HMI kon deze verbinding opzetten; drie aanvullende verbindingen naar beheer- en registratiepoorten mislukten en zijn in pfSense als **BLOCK** teruggevonden. Dit is een **gescopeerde P2-PASS**, geen bewijs dat de SIEM al events verwerkt. De HMI-agent is inmiddels handmatig geregistreerd en offline geïnstalleerd (**P3/P4 scoped PASS**), maar nog niet gestart. Sleutelimport, agentverbinding en File Integrity Monitoring-test volgen. [P3/P4-uitvoeringslog](Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md). [Lees de gesaneerde P2-testregistratie](Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md).

## Identiteit en bedrijfscontinuïteit

**Hoe weet je of centraal beleid een werkplek bereikt?** Ik koppelde een Windows 11-werkplek aan een domein op Windows Server 2025 en meldde me aan met een testaccount. Een centraal ingestelde regel beperkte voor die gebruiker de toegang tot het Configuratiescherm. Zo kon ik op de werkplek zelf controleren of het beleid effect had. [Lees de identiteitsproef](Projectlogboeken/2026-11-01-ad-dns-domainjoin-gpo-samenvatting.md)

**Wat gebeurt er als de fysieke host uitvalt?** De virtuele systemen delen één machine. Daardoor kan één storing meerdere diensten tegelijk raken. Voor dat scenario heb ik een herstelontwerp uitgewerkt met een aparte lokale herstelserver en een back-up buiten de locatie. De volgende stap is een systeem daadwerkelijk terugzetten en meten hoe lang het duurt voordat de dienst weer bruikbaar is. [Bekijk het herstelontwerp](Governance/M02-Phoenix-Recovery/README.md)

## Missies

De vijf missies bestrijken de onderliggende systemen, herstel na uitval, identiteit, netwerkbeveiliging en de beoordeling van maatregelen. De stand hieronder is van 27 november 2026. Voor alle vijf staat de eerste milestone nog open.

| Missie | Voortgang |
|---|---|
| [M01 · Hypervisor Fortress](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/42) | Een deel van de controles op host en hypervisor is uitgevoerd. Voor klembord en slepen tussen host en gast geldt een uitzondering op geselecteerde Windows-VM’s. |
| [M02 · Phoenix Recovery](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/43) | Het herstelontwerp ligt er. Een restore op een afzonderlijke host moet nog worden aangetoond. |
| [M03 · Identity Dominion](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/44) | Centraal gebruikersbeheer met Active Directory, naamomzetting (DNS), aanmelden op het domein en één groepsbeleid zijn getest. De uitbreiding met Entra ID is gepland. |
| [M04 · Network Citadel](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/45) | PLC/HMI-functionaliteit en gerichte firewallblokkeringen zijn getest; F13–F15 hebben scoped PASS vanaf de beheer-VM en F24 voor WAN→OT op TCP/502 en TCP/8080. **AC05 P1–P4 TESTED / scoped PASS:** de SIEM heeft een vaste adresreservering en een nauw begrensde HMI→SIEM TCP/1514-verbinding werkt; drie andere poorten zijn met pfSense-default-deny-logs als geblokkeerd aangetoond. De HMI-agent is geregistreerd en offline geïnstalleerd; service nog inactive. Sleutelimport, agentverbinding, FIM-detectie, bewijsreview en integrale AC05/AC04/AC07 blijven open. [P3/P4-log](Projectlogboeken/2026-11-27-m04-ac05-p3-p4-offline-agentinstallatie.md). [P2-testlog](Projectlogboeken/2026-11-27-m04-ac05-p2-ot-siem-firewallvalidatie.md) · [Publieke testmatrix](Labs/M04-Network-Citadel/M04-AC04-AC07-TESTMATRIX.csv) |
| [M05 · Compliance Sentinel](https://github.com/SamAsgar/Hybrid-Theory-Public/issues/46) | De onderzoeksopzet is goedgekeurd. De eerste casus is IN PROGRESS: vijfdelige kennistraining afgerond; assessment en eigenaarreview open. [Educatief dossier](Labs/M05-Compliance-Sentinel/C04_Network_Segmentation_OT/M05-MINI-01_ISO27001_Control_Assessment/README.md). |

## Bewijs en logboeken

Het [publieke Labs](Labs/README.md) koppelt tests aan gesaneerd bewijsmateriaal. De [M01-bewijsindex](Labs/M01-Hypervisor-Fortress/EVIDENCE-INDEX.md) registreert 82 screenshots, waarvan 46 gepubliceerd. De [M04-galerij](Labs/M04-Network-Citadel/M04-GALERIJ.md) bevat 350 gepubliceerde beelden verdeeld over 22 fasen.

[Projectoverzicht 28–30 november](Projectlogboeken/2026-11-30-projectoverzicht-48uur.md) · [Alle projectlogboeken](Projectlogboeken/README.md) · [Roadmap](Projectlogboeken/ROADMAP.md) · [Statuslegenda](Governance/STATUSLEGENDA.md)


## About addresses and evidence (English)

**Synthetic infrastructure addresses.** The IPv4 addresses in the architecture diagrams, address plans and firewall and traffic-flow tables are **synthetic documentation addresses** from `10.84.0.0/16`. They keep the prefixes, subnet relationships, gateways, DHCP, NAT and firewall relationships, ports and test outcomes of the lab. They are not the real lab addresses, and no lab system uses them. The real addresses and their mapping stay private.

This repository holds four kinds of material:

- **Sanitized evidence:** authentic screenshots from the real lab, marked *SANITIZED EVIDENCE*. Identifiers are irreversibly masked, replaced by official alias labels such as `PLC01_OT_IP`, or covered by neutral `REDACTED_*` masks. Screenshots never show synthetic addresses.
- **Context evidence:** reconstructed text renderings of private originals, marked *CONTEXT EVIDENCE*. This applies to the 51 published M04 phase-21 renderings. They are not authentic screenshots and only provide context for the test results recorded in the evidence descriptions.
- **Synthetic architecture representations:** diagrams and tables that describe the real lab with synthetic addresses. They are illustrations, not test evidence.
- **M05-MINI-01 case reports (PDF):** these reports combine three parts that must be read separately:
  - a **fictional business case** (a fictional distribution centre), whose scenario and impact are hypothetical;
  - **fictional example addressing**: marked RFC 5737 TEST-NET-1 addresses and locally administered MAC addresses. They are documentation examples, neither the real lab addresses nor the synthetic `10.84.0.0/16` addresses;
  - **real M04 test results** from this lab, assessed within their recorded test scope. No new live tests were performed for the reports.

## Portfolio

[Bekijk geselecteerde onderzoeksrapporten](Portfolio/README.md) · [Labs en technische bewijsvoering](Labs/README.md).
