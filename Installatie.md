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

**Breaking change voor wifi-testbuilds in v2.0.0.** De popup blijft verborgen zolang de geïnstalleerde integratieversie niet aan de onderstaande minimumversie voldoet.

Huidige kanalen en breedtes verschijnen als de geselecteerde hoofd-Deco ze rapporteert. De knop **Wifi scannen en optimaliseren** vereist [dkwolf1/ha-deco v4.2.0-beta.1 of nieuwer](https://github.com/dkwolf1/ha-deco/releases/tag/v4.2.0-beta.1) en compatibele wifi-entiteiten voor je geselecteerde mesh. De kaart controleert de geïnstalleerde integratieversie via Home Assistant. Schakel de experimentele functie in en stel de SSH-vingerafdruk in bij de integratie om de beschikbare acties als beheerder te gebruiken. [Handleiding voor de wifi-monitor](https://github.com/dkwolf1/ha-tplink-card#wifi-kanalen-en-experimentele-optimalisatie)

[Deutsch](https://github.com/dkwolf1/ha-tplink-card#wlan-auf-deutsch) · [Français](https://github.com/dkwolf1/ha-tplink-card#wi-fi-en-français)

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
- **Live doorvoer en een lege grafiek.** Controleer of Home Assistant Recorder de totale download- en uploadsensoren opneemt.
