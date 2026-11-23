# Installation and layout

[Home](Home) · [Nederlands](Installatie)

Set up [the TP-Link Deco integration](https://github.com/dkwolf1/ha-deco) first and check that your Deco units appear in Home Assistant.

1. In Home Assistant 2026.11 or later, open **Settings → Marketplace → Add from link**. Enter `https://github.com/dkwolf1/ha-tplink-card` and select **Dashboard** if asked.
2. Open **ha-tplink-card**, install it, and reload your browser. If you manage resources in YAML, use the JavaScript module path shown by Marketplace.
3. Edit your dashboard and choose **ha-tplink-card** under **Add card**. For a YAML card, use `type: custom:tplink-deco-mesh-card`.

For older installations with HACS, use the [HACS repository link](https://my.home-assistant.io/redirect/hacs_repository/?owner=dkwolf1&repository=ha-tplink-card&category=plugin). For a local test, follow the [manual installation steps](https://github.com/dkwolf1/ha-tplink-card#manual-installation). Use a single dashboard resource for the card.

## Make the card wider

Leave the card's layout setting at **Automatisch** (automatic). The card uses two columns when it has at least 800 px of space. For a dedicated tab, choose **Panel (1 card)** and place the card there on its own.

On an existing **Sections** tab, edit the **view YAML**. Set `max_columns: 3` at the top level. Under `sections:`, update the grid containing the card using the example below. Keep your other sections and card settings. `column_span: 3` gives the section room to grow and `columns: full` fills that section.

```yaml
- type: grid
  column_span: 3
  cards:
    - type: custom:tplink-deco-mesh-card
      grid_options:
        columns: full
        rows: auto
```

## Common problems

- **Card missing after installation.** Reload the browser and check the dashboard resource URL and the **JavaScript module** type.
- **Wrong mesh.** In the card editor, use **Mesh-installatie** to select the correct mesh.
- **Live traffic but an empty chart.** Check that Home Assistant Recorder records both the total download and upload sensors.
