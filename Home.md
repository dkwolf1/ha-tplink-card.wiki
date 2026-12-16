# ha-tplink-card

[Nederlands](Startpagina)

See your TP-Link Deco mesh in Home Assistant. The dashboard shows how Deco units are linked, which devices are connected, and how much traffic Deco reports. Select a Deco unit to see its connected clients and available diagnostics.

The card and editor follow your Home Assistant profile language. English and Dutch are available from version 1.7.0. Version 1.8.0 adds German and French. The card uses English for other languages.

![Wide view with four example Deco units, network traffic and diagnostics](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/main/docs/screenshots/desktop.png)

[Mobile screenshot](https://github.com/dkwolf1/ha-tplink-card/blob/main/docs/screenshots/mobile.png)

## Get started

1. Set up a [compatible TP-Link Deco integration](Installation#integration-compatibility) and check that Home Assistant lists your Deco units.
2. [Install the card](Installation) through Marketplace, HACS or manually.
3. [Make the card wider](Installation#make-the-card-wider) in a Sections view, or give it a dedicated Panel tab.

## Use the card

- **Mesh and clients** shows the connections reported by Deco and the devices connected to each unit.
- **Network activity** shows current download and upload rates. The chart uses measurements stored by Home Assistant Recorder.
- **Wi-Fi networks** shows network status and reported channels. The monitor and guest and IoT switches require compatible entities and a supported integration version. [Wi-Fi controls](Installation#wi-fi-scan-and-optimization)
- **Technical diagnostics** expands the per-Deco table and API details. Select a Deco to see its details higher on the card.
- **Mesh health check** shows ping replies and latency from Home Assistant under Technical diagnostics when enabled. [Check mesh health](Installation#check-mesh-health)
- **Client controls** let Home Assistant administrators optionally block, unblock or rename devices. [Set up client controls](Client-controls)
- **Find clients** searches the selected mesh by name, MAC or IP address. [Search and filter](Client-controls#find-clients-by-name-mac-or-ip)
- **Deco LED status and controls** show the expected LED state, the configured mode and off times. Administrators can edit a supported Deco. [Deco LED status and controls](Installation#deco-led-status-and-controls)
- **Restart controls** let administrators restart a Deco or the entire mesh when the selected integration provides the corresponding buttons. [Restart a Deco or the mesh](Installation#restart-a-deco-or-the-mesh)

If the card is missing, shows the wrong mesh, or has an empty chart, see [common problems](Installation#common-problems).

[Card repository](https://github.com/dkwolf1/ha-tplink-card) · [Latest release](https://github.com/dkwolf1/ha-tplink-card/releases/latest) · [Report a problem](https://github.com/dkwolf1/ha-tplink-card/issues/new/choose)
