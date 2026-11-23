# Installation and layout

[Home](Home) · [Nederlands](#installatie-en-weergave)

Set up [the TP-Link Deco integration](https://github.com/dkwolf1/ha-deco) first and check that it shows your Deco units in Home Assistant.

1. In Home Assistant 2026.11 or later, open **Settings → Marketplace → Add from link**. Enter `https://github.com/dkwolf1/ha-tplink-card` and select **Dashboard** if asked.
2. Open **ha-tplink-card**, install it, and reload your browser. If you manage resources in YAML, use the JavaScript module path shown by Marketplace.
3. Edit your dashboard and choose **ha-tplink-card** under **Add card**. For a YAML card, use `type: custom:tplink-deco-mesh-card`.

For older installations with HACS, use the [HACS repository link](https://my.home-assistant.io/redirect/hacs_repository/?owner=dkwolf1&repository=ha-tplink-card&category=plugin). For a local test, follow the [manual installation steps](https://github.com/dkwolf1/ha-tplink-card#manual-installation). Use a single dashboard resource for the card.

### Make the card wider

Leave **Formaat** set to **Automatisch**. The card uses two columns when it has at least 800 px of space. For a dedicated tab, choose **Panel (1 card)** and place the card there on its own.

On an existing **Sections** tab, edit the **view YAML**. Set `max_columns: 3` at the top level. In `sections:`, update the grid containing the card using the example below. Keep your other sections and the card settings you already use. `column_span: 3` gives the section room to grow and `columns: full` fills that section.

```yaml
- type: grid
  column_span: 3
  cards:
    - type: custom:tplink-deco-mesh-card
      grid_options:
        columns: full
        rows: auto
```

### Common problems

- **Card missing after installation.** Reload the browser and check the dashboard resource URL and the **JavaScript module** type.
- **Wrong mesh.** In the card editor, choose the right **Mesh-installatie**.
- **Live traffic but an empty chart.** Check that Home Assistant Recorder records both the total download and upload sensors.

## Installatie en weergave

Stel eerst de [TP-Link Deco-integratie](https://github.com/dkwolf1/ha-deco) in en controleer of je Deco-units zichtbaar zijn in Home Assistant.

1. Open in Home Assistant 2026.11 of nieuwer **Instellingen → Marketplace → Toevoegen via link**. Plak `https://github.com/dkwolf1/ha-tplink-card` en kies zo nodig **Dashboard**.
2. Open **ha-tplink-card**, installeer de kaart en vernieuw je browser. Beheer je bronnen via YAML, neem dan het pad van de JavaScript-module over uit Marketplace.
3. Bewerk je dashboard en kies **ha-tplink-card** onder **Kaart toevoegen**. Gebruik voor een YAML-kaart `type: custom:tplink-deco-mesh-card`.

Gebruik op oudere installaties met HACS de [HACS-link](https://my.home-assistant.io/redirect/hacs_repository/?owner=dkwolf1&repository=ha-tplink-card&category=plugin). Voor een lokale test volg je de stappen voor [handmatig installeren](https://github.com/dkwolf1/ha-tplink-card#handmatig). Gebruik één dashboardbron voor de kaart.

### Kaart breder maken

Laat **Formaat** op **Automatisch** staan. Vanaf 800 px kaartbreedte gebruikt de kaart twee kolommen. Wil je een eigen tabblad voor de kaart, kies dan **Paneel (1 kaart)** en plaats de kaart daar alleen.

Open op een bestaand tabblad met **Secties** de **YAML van het tabblad**. Zet `max_columns: 3` op het hoogste niveau. Pas onder `sections:` de sectie met de kaart aan volgens het [YAML-voorbeeld hierboven](#make-the-card-wider). Behoud je andere secties en kaartinstellingen. Met `column_span: 3` krijgt de sectie meer ruimte. Met `columns: full` vult de kaart die sectie.

### Veelvoorkomende problemen

- **Kaart ontbreekt na installatie.** Vernieuw je browser en controleer het pad van de dashboardbron en het type **JavaScript-module**.
- **Verkeerde mesh.** Kies in de kaarteditor de juiste **Mesh-installatie**.
- **Live doorvoer en een lege grafiek.** Controleer of Home Assistant Recorder de totale download- en uploadsensoren opneemt.
