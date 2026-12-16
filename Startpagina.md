# ha-tplink-card

[English](Home)

Bekijk je TP-Link Deco-mesh in Home Assistant. De kaart laat zien hoe je Deco-units zijn gekoppeld, welke apparaten verbonden zijn en hoeveel verkeer Deco rapporteert. Selecteer een Deco-unit om de verbonden apparaten en beschikbare diagnosegegevens te bekijken.

De kaart en editor volgen de taal van je Home Assistant-profiel. Engels en Nederlands zijn beschikbaar vanaf versie 1.7.0. Versie 1.8.0 voegt Duits en Frans toe. Voor overige talen gebruikt de kaart Engels.

![Brede weergave met vier voorbeeldunits, netwerkverkeer en diagnostiek](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/main/docs/screenshots/desktop.png)

[Mobiele weergave](https://github.com/dkwolf1/ha-tplink-card/blob/main/docs/screenshots/mobile.png)

## Aan de slag

1. Stel een [compatibele TP-Link Deco-integratie](Installatie#compatibele-integraties) in en controleer of Home Assistant je Deco-units toont.
2. [Installeer de kaart](Installatie) via Marketplace, HACS of handmatig.
3. [Maak de kaart breder](Installatie#kaart-breder-maken) op een bestaand tabblad met secties of geef haar een eigen paneeltabblad.

## Wat je op de kaart ziet

- **Mesh en clients** toont de door Deco gemelde koppelingen en de verbonden apparaten per unit.
- **Netwerkactiviteit** toont de actuele download- en uploadsnelheid. De grafiek gebruikt metingen die Home Assistant Recorder opslaat.
- **WiFi-netwerken** toont de netwerkstatus en gemelde kanalen. De monitor en de gast- en IoT-schakelaars vereisen compatibele entiteiten en een ondersteunde integratieversie. [Wifi-bediening](Installatie#wifi-scannen-en-optimaliseren)
- Open **Technische diagnose** voor de tabel per Deco en de API-details. Selecteer een Deco om zijn details hoger op de kaart te zien.
- De optionele **Meshcontrole** toont pingantwoorden en reactietijd vanaf Home Assistant onder Technische diagnose. [Mesh controleren](Installatie#mesh-controleren)
- **Clientbeheer** laat Home Assistant-beheerders optioneel apparaten blokkeren, deblokkeren of hernoemen. [Clientbeheer instellen](Clientbeheer)
- **Clients zoeken** doorzoekt de gekozen mesh op naam, MAC- of IP-adres. [Zoeken en filteren](Clientbeheer#clients-zoeken-op-naam-mac-of-ip)
- **Deco-leds** tonen de verwachte ledstand, de instelling en de uitschakeltijden. Beheerders kunnen een ondersteunde Deco wijzigen. [Deco-leds bekijken en wijzigen](Installatie#deco-leds-bekijken-en-wijzigen)
- **Herstartbediening** laat beheerders een Deco of de hele mesh herstarten als de gekozen integratie de bijbehorende knoppen levert. [Een Deco of de mesh herstarten](Installatie#een-deco-of-de-mesh-herstarten)

Ontbreekt de kaart, zie je de verkeerde mesh of blijft de grafiek leeg? Bekijk [veelvoorkomende problemen](Installatie#veelvoorkomende-problemen).

[Broncode](https://github.com/dkwolf1/ha-tplink-card) · [Laatste release](https://github.com/dkwolf1/ha-tplink-card/releases/latest) · [Probleem melden](https://github.com/dkwolf1/ha-tplink-card/issues/new/choose)
