# Installatie en weergave

[Startpagina](Startpagina) · [English](Installation)

## Compatibele integraties

Gebruik voor alleen-lezenweergave [amosyuen/ha-tplink-deco](https://github.com/amosyuen/ha-tplink-deco), [dkwolf1/ha-deco](https://github.com/dkwolf1/ha-deco) of een andere integratie die compatibele `tplink_deco`-entiteiten aanbiedt. Controleer of je Deco-units zichtbaar zijn in Home Assistant. Voor optioneel [clientbeheer](Clientbeheer) heb je `dkwolf1/ha-deco` v4.0.0 of nieuwer nodig voor blokkeren en deblokkeren, en v4.1.0 of nieuwer voor hernoemen.

## De kaart installeren

1. Open in Home Assistant 2026.11 of nieuwer **Instellingen → Marketplace** en zoek in de standaardcatalogus op **ha-tplink-card**.
2. Open **ha-tplink-card**, installeer de kaart en vernieuw je browser. Beheer je bronnen via YAML, neem dan het pad van de JavaScript-module over uit Marketplace.
3. Bewerk je dashboard en kies **ha-tplink-card** onder **Kaart toevoegen**. Gebruik voor een YAML-kaart `type: custom:tplink-deco-mesh-card`.

Gebruik op oudere installaties met HACS de [HACS-link](https://my.home-assistant.io/redirect/hacs_repository/?owner=dkwolf1&repository=ha-tplink-card&category=plugin). Voor een lokale test volg je de stappen voor [handmatig installeren](https://github.com/dkwolf1/ha-tplink-card#handmatig). Gebruik één dashboardbron voor de kaart.

## Wifi scannen en optimaliseren

**Gewijzigde versievereiste in ha-tplink-card v3.0.0.** De knop **Wifi scannen en optimaliseren** en de schakelaars **Gastwifi** en **IoT-wifi 2,4 GHz** vereisen **dkwolf1/ha-deco v4.2.0-beta.2 of nieuwer**. Oudere versies kunnen gemelde kanalen, kanaalbreedtes en netwerkstatus blijven tonen. [ha-deco v4.2.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.2.0)

Kies bij meerdere meshes de juiste hoofd-Deco onder **Mesh-installatie**. Home Assistant-beheerders kunnen de schakelaars onder **WiFi-netwerken** gebruiken als de gekozen mesh de bijbehorende entiteiten aanbiedt. Schakel voor scannen en optimaliseren ook de experimentele functie in en stel de SSH-vingerafdruk in bij de integratie. [Wifi instellen en bedienen](https://github.com/dkwolf1/ha-tplink-card#wifi-kanalen-en-experimentele-optimalisatie)

[Deutsch](https://github.com/dkwolf1/ha-tplink-card#wlan-auf-deutsch) · [Français](https://github.com/dkwolf1/ha-tplink-card#wi-fi-en-français)

## Deco-leds bekijken en wijzigen

**Compatibiliteit.** Deze functie is beschikbaar vanaf kaartversie v3.5.0 en gebruikt de ledondersteuning die is voorbereid voor ha-deco v4.9.0. De geïnstalleerde integratie bepaalt per Deco welke gegevens en bediening beschikbaar zijn.

Met een compatibele [ha-deco](https://github.com/dkwolf1/ha-deco)-build die de ledstandsensor levert, toont het meshdiagram een lampje op elke Deco met ledgegevens. Selecteer een Deco en bekijk **Led** in de details. Je ziet **Altijd aan**, **Altijd uit**, **Gepland uit** met de gemelde tijden of **Volgt hoofd-Deco**. Het lampje toont de verwachte stand op basis van de instelling en het schema in de tijdzone van Home Assistant.

Meld je aan als Home Assistant-beheerder om **Led wijzigen** te gebruiken. Zet ledbediening aan in de integratie en kies bij meerdere meshes de gewenste **Mesh-installatie**. De kaart toont de standen waarvoor de integratie een actie aanbiedt en `can_control: true` meldt voor de gekozen Deco. Kies de nieuwe stand, vul bij een schema beide tijden in en bevestig. Het schema kan over middernacht lopen. Je kunt ook een ondersteunde hoofd-Deco wijzigen. Deco’s die hem volgen nemen de instelling over. De kaart werkt de weergave bij zodra Home Assistant de nieuwe instelling meldt.

Ontbreekt **Led wijzigen**? Controleer of je beheerder bent, of ledbediening aanstaat in de integratie en of de ledstandsensor van de Deco `can_control: true` meldt. Volgers tonen de overgenomen instelling.

## Een Deco of de mesh herstarten

Vanaf kaartversie v3.1.0 kunnen Home Assistant-beheerders een Deco of de hele mesh herstarten. Hiervoor is een ha-deco-build met herstartentiteiten nodig. Die entiteiten ontbreken in de gepubliceerde ha-deco-release v4.2.0.

1. Open de apparaatpagina in Home Assistant en schakel **Deco herstarten** in voor de betreffende Deco of **Mesh herstarten** op de hoofd-Deco.
2. Selecteer in de kaart een Deco en gebruik het herstarticoon in het detailpaneel. Voor de hele mesh open je **Beheer** boven het meshdiagram. Kies bij meerdere meshes eerst de juiste integratie-instance in de kaarteditor.
3. Lees de waarschuwing. Vraagt de integratie om bevestiging, klik dan zelf binnen 30 seconden op **Herstart bevestigen** met hetzelfde beheerdersaccount.

Ontbreekt de bediening? Controleer of de knopentiteit bij de gekozen Deco-installatie hoort, ingeschakeld is en beschikbaar is. Ontbreekt een Deco in het overzicht, controleer dan of zijn apparaattracker is ingeschakeld.

## Mesh controleren

Zet vanaf **ha-tplink-card v3.3.0** **Meshcontrole tonen** aan in de kaarteditor of stel `mesh_health_check: true` in via YAML. Kies bij meerdere meshes eerst de juiste **Mesh-installatie**.

Open **Technische diagnose**. **Mesh controleren** verschijnt als Home Assistant de actie `tplink_deco.check_mesh_health` aanbiedt voor de gekozen installatie. De sensor voor de laatste meshcontrole kan het rapport ook tonen als de actie ontbreekt.

Het rapport toont per Deco de laatst gemelde verbinding, het aantal pingantwoorden en de gemiddelde reactietijd heen en terug vanaf Home Assistant. De verbindingskolom toont wat Deco heeft gemeld. **Geen antwoord** betekent dat de ping onbeantwoord bleef. De online status van Deco staat in het meshdiagram.

## Backhaul en satellietdiagnose

Onder **Technische diagnose** telt **Backhaul** de bekabelde, draadloze en onbekende satellietverbindingen. Een bekabelde satelliet zonder gemelde gekoppelde Deco toont **Ethernet-backhaul**. De kaart tekent lijnen op basis van de gemelde topologie.

CPU- en geheugengebruik per satelliet verschijnen als de integratie die sensoren levert. Dit hangt af van het Deco-model en de firmware. Zie [ha-deco v4.8.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.8.0).

## Kaart breder maken

Laat **Formaat** op **Automatisch** staan. Vanaf 800 px kaartbreedte gebruikt de kaart twee kolommen. Wil je een eigen tabblad voor de kaart, kies dan **Paneel (1 kaart)** en plaats de kaart daar alleen.

Open op een bestaand tabblad met **Secties** de **YAML van het tabblad**. Zet `max_columns: 3` op het hoogste niveau. Pas onder `sections:` de sectie met de kaart aan volgens het voorbeeld hieronder. Behoud je andere secties en kaartinstellingen. Met `column_span: 3` krijgt de sectie meer ruimte. Met `columns: full` vult de kaart die sectie.

```yaml
- type: grid
  column_span: 3
  cards:
    - type: custom:tplink-deco-mesh-card
      grid_options:
        columns: full
        rows: auto
```

## Veelvoorkomende problemen

- **Kaart ontbreekt na installatie.** Vernieuw je browser en controleer het pad van de dashboardbron en het type **JavaScript-module**.
- **Verkeerde mesh.** Kies in de kaarteditor de juiste **Mesh-installatie**.
- **Wifi-bediening ontbreekt.** Controleer de geïnstalleerde ha-deco-versie, de gekozen mesh en de bijbehorende entiteiten. Gebruik voor de acties een Home Assistant-beheerdersaccount.
- **Live doorvoer en een lege grafiek.** Controleer of Home Assistant Recorder de totale download- en uploadsensoren opneemt.
