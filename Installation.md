# Installation and layout

[Home](Home) · [Nederlands](Installatie)

## Integration compatibility

For read-only monitoring, use [amosyuen/ha-tplink-deco](https://github.com/amosyuen/ha-tplink-deco), [dkwolf1/ha-deco](https://github.com/dkwolf1/ha-deco), or another integration that provides compatible `tplink_deco` entities. Check that your Deco units appear in Home Assistant. Optional [client controls](Client-controls) require `dkwolf1/ha-deco` v4.0.0 or later for blocking and unblocking, and v4.1.0 or later for renaming.

## Install the card

1. In Home Assistant 2026.11 or later, open **Settings → Marketplace** and search for **ha-tplink-card** in the default catalog.
2. Open **ha-tplink-card**, install it, and reload your browser. If you manage resources in YAML, use the JavaScript module path shown by Marketplace.
3. Edit your dashboard and choose **ha-tplink-card** under **Add card**. For a YAML card, use `type: custom:tplink-deco-mesh-card`.

For older installations with HACS, use the [HACS repository link](https://my.home-assistant.io/redirect/hacs_repository/?owner=dkwolf1&repository=ha-tplink-card&category=plugin). For a local test, follow the [manual installation steps](https://github.com/dkwolf1/ha-tplink-card#manual-installation). Use a single dashboard resource for the card.

## Wi-Fi scan and optimization

**Compatibility change in ha-tplink-card v3.0.0.** The **Wi-Fi scan and optimization** button and the **Guest Wi-Fi** and **IoT Wi-Fi 2.4 GHz** switches require **dkwolf1/ha-deco v4.2.0-beta.2 or later**. Earlier versions can still show reported channels, widths and network status. [ha-deco v4.2.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.2.0)

Select the relevant main Deco under **Mesh installation** if you have multiple meshes. Home Assistant administrators can use the switches in **Wi-Fi networks** when the selected mesh provides the corresponding entities. To scan and optimize, also enable the experimental feature and configure the SSH host fingerprint in the integration. [Wi-Fi setup and controls](https://github.com/dkwolf1/ha-tplink-card#wi-fi-channels-and-experimental-optimization)

[Deutsch](https://github.com/dkwolf1/ha-tplink-card#wlan-auf-deutsch) · [Français](https://github.com/dkwolf1/ha-tplink-card#wi-fi-en-français)

## Deco LED status and controls

**Compatibility.** This feature is available in card v3.5.0 and uses the LED support prepared for ha-deco v4.9.0. Availability depends on what the installed integration reports for each Deco.

With a compatible [ha-deco](https://github.com/dkwolf1/ha-deco) build that exposes the LED mode sensor, the mesh diagram shows a lamp on each Deco with LED data. Select a Deco to see **LED** in its details. The panel shows **Always on**, **Always off**, **Scheduled off** with the reported times, or **Follows main Deco**. The indicator shows the expected state from the configured mode and schedule in the Home Assistant time zone.

Sign in as a Home Assistant administrator to use **Change LED**. Enable LED control in the integration and, if you have multiple meshes, select the intended **Mesh installation**. The card offers the modes for which the integration provides an action and reports `can_control: true` for the selected Deco. Select the new mode, enter both off times for a schedule, and confirm. Schedules can span midnight. A supported main Deco can be changed too, and its followers inherit the setting. The card updates when Home Assistant reports the new setting.

If **Change LED** is missing, check that you have administrator rights, that LED control is enabled, and that the Deco’s LED mode sensor reports `can_control: true`. Followers display the inherited setting.

## Restart a Deco or the mesh

Card v3.1.0 adds restart controls for Home Assistant administrators. They require a ha-deco build that supplies restart button entities. The published ha-deco v4.2.0 release does not include them.

1. Open the Deco device page in Home Assistant and enable **Reboot Deco** for the device or **Reboot mesh** on the main Deco.
2. In the card, select a Deco and use the restart icon in the detail panel, or open **Manage** above the mesh diagram to restart the whole mesh. With multiple meshes, select the intended integration entry in the card editor.
3. Read the warning. If prompted, click **Confirm restart** yourself within 30 seconds using the same administrator account.

If the restart control is missing, check that its button entity belongs to the selected Deco setup and is enabled and available. For a missing Deco, check that its device tracker is enabled.

## Check mesh health

Starting with **ha-tplink-card v3.3.0**, enable **Show mesh health check** in the card editor or set `mesh_health_check: true` in YAML. Select **Mesh installation** first if you have multiple meshes.

Open **Technical diagnostics**. **Check mesh** appears when Home Assistant provides `tplink_deco.check_mesh_health` for the selected setup. A **Last mesh check** sensor can supply the latest report even when the action is unavailable.

The report lists each unit’s last reported link, ping replies and average round-trip time from Home Assistant. The connection column shows what Deco reported. **No reply** means the ping was unanswered. The mesh diagram shows the separate Deco online status.

## Backhaul and satellite diagnostics

Under **Technical diagnostics**, **Backhaul** counts wired, wireless and unknown satellite connections. A wired satellite without a reported upstream Deco shows **Ethernet backhaul**. The map uses the reported topology for its links.

Satellite CPU and memory appear when the integration provides those sensors. Availability depends on the Deco model and firmware. See [ha-deco v4.8.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.8.0).

## Make the card wider

Leave the card's layout setting on **Automatic**. The card uses two columns when it has at least 800 px of space. For a dedicated tab, choose **Panel (1 card)** and place the card there on its own.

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
- **Wrong mesh.** In the card editor, use **Mesh installation** to select the correct mesh.
- **Wi-Fi controls missing.** Check the installed ha-deco version, the selected mesh and the corresponding entities. For actions, use a Home Assistant administrator account.
- **Live traffic but an empty chart.** Check that Home Assistant Recorder records both the total download and upload sensors.
