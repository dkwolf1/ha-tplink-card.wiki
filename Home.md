# ha-tplink-card

[English](#english) · [Nederlands](#nederlands)

## English

A dashboard card that brings your TP-Link Deco mesh into Home Assistant. See how your Deco units are linked, which devices are connected, and how much traffic Deco reports. Select a Deco unit to see its connected clients and available diagnostics.

![Wide layout showing four example Deco units, network traffic and diagnostics](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/main/docs/screenshots/desktop.png)

[Mobile screenshot](https://github.com/dkwolf1/ha-tplink-card/blob/main/docs/screenshots/mobile.png)

### Get started

1. Set up the [TP-Link Deco integration](https://github.com/dkwolf1/ha-deco) and check that it shows your Deco units in Home Assistant.
2. [Install the card](Installation) via Marketplace and add it to your dashboard. The guide also links to HACS and manual installation.
3. [Make the card wider](Installation#make-the-card-wider) in an existing Sections view, or give it its own Panel tab.

### Use the dashboard

- **Mesh and clients** shows your Deco units, their reported connections, and the devices connected to each unit.
- **Network activity** shows live download and upload rates. The history chart uses measurements stored by Home Assistant Recorder.
- **Wi-Fi and diagnostics** shows Wi-Fi network status and any available CPU, memory, backhaul, and API measurements. Availability varies by Deco model and enabled entities.
- **Client controls** let Home Assistant administrators block or unblock devices after opting in. The card starts in read-only mode. [Set up client controls](Client-controls)

If the card is missing, shows the wrong mesh, or has an empty chart, start with [common problems](Installation#common-problems).

## Nederlands

Een Home Assistant-dashboardkaart voor je TP-Link Deco-mesh. Bekijk hoe je Deco-units zijn gekoppeld, welke apparaten verbonden zijn en hoeveel verkeer Deco rapporteert. Selecteer een Deco-unit om de verbonden apparaten en beschikbare diagnosegegevens te bekijken.

### Aan de slag

1. Stel de [TP-Link Deco-integratie](https://github.com/dkwolf1/ha-deco) in en controleer of je Deco-units in Home Assistant verschijnen.
2. [Installeer de kaart](Installation#installatie-en-weergave) via Marketplace en voeg haar toe aan je dashboard. In de handleiding staan ook links voor HACS en handmatige installatie.
3. [Maak de kaart breder](Installation#kaart-breder-maken) op een bestaand tabblad met secties of geef haar een eigen paneeltabblad.

### Wat je op de kaart ziet

- **Mesh en clients** toont je Deco-units, hun gemelde koppelingen en de apparaten per unit.
- **Netwerkactiviteit** toont de actuele download- en uploadsnelheid. De grafiek gebruikt metingen die Home Assistant Recorder heeft opgeslagen.
- **WiFi en diagnose** toont de netwerkstatus en beschikbare metingen voor CPU, geheugen, backhaul en API. Wat je ziet, hangt af van het Deco-model en welke entiteiten aanstaan.
- **Clientbeheer** laat Home Assistant-beheerders apparaten blokkeren en deblokkeren als ze de functie aanzetten. De kaart is standaard alleen-lezen. [Clientbeheer instellen](Client-controls#clientbeheer)

Ontbreekt de kaart, zie je de verkeerde mesh of blijft de grafiek leeg? Bekijk [veelvoorkomende problemen](Installation#veelvoorkomende-problemen).

[Repository](https://github.com/dkwolf1/ha-tplink-card) · [Latest release / Laatste release](https://github.com/dkwolf1/ha-tplink-card/releases/latest) · [Report a problem / Probleem melden](https://github.com/dkwolf1/ha-tplink-card/issues/new/choose)
