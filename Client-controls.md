# Client controls

[Home](Home) · [Nederlands](#clientbeheer)

The card is read-only by default. A Home Assistant administrator can enable blocking or renaming separately in the card editor.

### Block or unblock a client

Blocking requires **ha-tplink-card v1.5.0 or later** and [ha-deco v4.0.0 or later](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0).

1. Edit the card and enable **Clientbeheer toestaan**. Keep the **Clients** section visible.
2. If Home Assistant manages several Deco meshes, choose the intended one under **Mesh-installatie**.
3. Open **Clientbeheer**. Choose the client and confirm before blocking. The card shows the result returned by Deco or an error.

For a YAML card, set `client_controls: true`. With multiple meshes, select the integration entry in the editor or set its exact `entry_id` in YAML. The card passes that entry to `tplink_deco.set_client_blocked` as `config_entry_id`.

If buttons are missing, check your admin account, whether the action exists, and whether the tracked client has a known MAC and belongs to the selected mesh. Known offline clients can also appear. Online/offline describes connectivity. The block result shown in the card reflects the last action verified by Deco from this card.

### Rename a connected client

Renaming requires **ha-tplink-card v1.6.0 or later** and a version of [ha-deco](https://github.com/dkwolf1/ha-deco) that exposes `tplink_deco.rename_client`.

1. Enable **Deco-clients hernoemen toestaan** in the card editor, or set `client_rename: true` in YAML. Keep **Clients** visible.
2. If you manage multiple meshes, select the right **Mesh-installatie** or set its `entry_id` in YAML.
3. Under **Clientbeheer**, select **Hernoemen** next to a connected client. Enter a name of up to 32 UTF-8 bytes and select **Hernoemen bevestigen**.

The option is available to admins when the card can verify the client's MAC address and mesh. The name changes on the Deco and the entity ID stays the same. The card shows errors and uses the new name once Home Assistant reports it.

![Client rename dialog with an example name and a confirmation button](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/v1.6.0/docs/screenshots/client-rename.png)

## Clientbeheer

De kaart is standaard alleen-lezen. Een Home Assistant-beheerder kan blokkeren en hernoemen afzonderlijk aanzetten in de kaarteditor.

### Een client blokkeren of deblokkeren

Voor blokkeren heb je **ha-tplink-card v1.5.0 of nieuwer** en [ha-deco v4.0.0 of nieuwer](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0) nodig.

1. Bewerk de kaart en zet **Clientbeheer toestaan** aan. Laat het onderdeel **Clients** zichtbaar.
2. Beheer je meerdere Deco-meshes in Home Assistant, kies dan de juiste onder **Mesh-installatie**.
3. Open **Clientbeheer**. Kies het apparaat en bevestig een blokkade. De kaart toont de uitkomst van Deco of een foutmelding.

Gebruik in YAML `client_controls: true`. Kies bij meerdere meshes de installatie in de editor of geef de exacte `entry_id` op in YAML. De kaart geeft die installatie als `config_entry_id` mee aan `tplink_deco.set_client_blocked`.

Ontbreken de knoppen, controleer dan je beheerdersaccount, de beschikbaarheid van de actie en of het gevolgde apparaat een bekende MAC heeft en bij de gekozen mesh hoort. Ook bekende offline apparaten kunnen in de lijst staan. Online/offline geeft de verbinding aan. De blokkeeruitkomst op de kaart hoort bij de laatste actie die Deco voor deze kaart heeft bevestigd.

### Een verbonden client hernoemen

Voor hernoemen heb je **ha-tplink-card v1.6.0 of nieuwer** nodig en een versie van [ha-deco](https://github.com/dkwolf1/ha-deco) die `tplink_deco.rename_client` aanbiedt.

1. Zet **Deco-clients hernoemen toestaan** aan in de kaarteditor of gebruik `client_rename: true` in YAML. Laat **Clients** zichtbaar.
2. Kies bij meerdere meshes de juiste **Mesh-installatie** of stel de bijbehorende `entry_id` in via YAML.
3. Kies onder **Clientbeheer** voor **Hernoemen** bij een verbonden client. Voer een naam in van maximaal 32 UTF-8-bytes en kies **Hernoemen bevestigen**.

De optie is beschikbaar voor beheerders als de kaart het MAC-adres en de mesh van de client kan verifiëren. De naam wijzigt op de Deco en de entiteits-ID blijft gelijk. De kaart toont eventuele fouten en gebruikt de nieuwe naam zodra Home Assistant die doorgeeft. [Bekijk het hernoemvenster](#rename-a-connected-client)
