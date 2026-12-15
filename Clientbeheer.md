# Clientbeheer

[Startpagina](Startpagina) · [English](Client-controls)

De kaart is standaard alleen-lezen. Een Home Assistant-beheerder kan blokkeren en hernoemen afzonderlijk aanzetten.

## Clients zoeken op naam, MAC of IP

Kies vanaf **ha-tplink-card v3.2.0** **Clients zoeken** onder **Clientactiviteit**. Zoek op naam, MAC- of IP-adres en filter op Deco of verbindingstype. Kies een gekoppelde Deco om de details te openen.

De lijst toont de laatst door Home Assistant gemelde adressen. Ontbreekt een waarde, dan zie je een streepje. Kies bij meerdere meshes de juiste **Mesh-installatie** in de kaarteditor. Ingeschakelde clientacties verschijnen ook bij de zoekresultaten als je beheerdersrechten hebt en de integratie de actie ondersteunt.

## DHCP-reserveringen

Vanaf kaartversie v3.4.0 met [ha-deco v4.7.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.7.0) toont **Clients zoeken** het **Gereserveerd IP** apart van het **Actueel IP** als er een reservering is gemeld. Zet **Aantal DHCP-reserveringen tonen** aan om het gemelde totaal te zien bij de details van de hoofd-Deco. De kaart toont nul als de integratie nul meldt.

Zet experimentele DHCP-reserveringen aan in de integratie en schakel **DHCP-reserveren toestaan** in de kaarteditor in. Alleen Home Assistant-beheerders kunnen deze bediening gebruiken. De Deco moet in routermodus staan en DHCP verzorgen. Open de clientdetails en kies **IP reserveren** of **Reservering opheffen**. Opheffen vereist de actie uit [ha-deco v4.8.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.8.0). Bij beide acties kan wifi kort wegvallen. Na opheffen kan de client zijn actuele IP behouden tot de lease wordt vernieuwd.

## Een apparaat blokkeren of deblokkeren

Je hebt **ha-tplink-card v1.5.0 of nieuwer** en [ha-deco v4.0.0 of nieuwer](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0) nodig.

1. Zet **Clientbeheer toestaan** aan in de kaarteditor of gebruik `client_controls: true` in YAML. Laat **Clients** zichtbaar.
2. Beheer je meerdere meshes, kies dan de juiste onder **Mesh-installatie** of stel de exacte `entry_id` in via YAML.
3. Kies onder **Clientbeheer** voor **Blokkeren** of **Deblokkeren**. Bevestig een blokkade. De kaart toont de door Deco gemelde uitkomst of een foutmelding.

De kaart gebruikt het geverifieerde MAC-adres en de mesh-installatie voor `tplink_deco.set_client_blocked`. Ook bekende offline apparaten komen in aanmerking. De getoonde blokkeeruitkomst hoort bij de laatste actie die Deco vanuit deze kaart heeft bevestigd.

## Een verbonden apparaat hernoemen

Je hebt **ha-tplink-card v1.6.0 of nieuwer** en [ha-deco v4.1.0 of nieuwer](https://github.com/dkwolf1/ha-deco/releases/tag/v4.1.0) met de actie `tplink_deco.rename_client` nodig.

1. Zet **Deco-clients hernoemen toestaan** aan in de kaarteditor of gebruik `client_rename: true` in YAML. Laat **Clients** zichtbaar.
2. Kies bij meerdere meshes de juiste **Mesh-installatie** of stel de bijbehorende `entry_id` in via YAML.
3. Kies onder **Clientbeheer** voor **Hernoemen** bij een verbonden apparaat. Voer een naam in van maximaal 32 UTF-8-bytes en kies **Hernoemen bevestigen**.

De kaart verifieert de mesh en het MAC-adres van het apparaat. De naam wijzigt op de Deco en de entiteits-ID blijft gelijk. De kaart toont eventuele fouten en geeft de nieuwe naam weer zodra Home Assistant die doorgeeft.

![Hernoemvenster met een voorbeeldnaam en een knop om te bevestigen](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/v1.6.0/docs/screenshots/client-rename.png)

Ontbreken de knoppen, controleer dan je beheerdersaccount, de gekozen mesh en of Home Assistant de bijbehorende actie aanbiedt. Controleer bij hernoemen ook of het apparaat verbonden is.
