# Client controls

[Home](Home) · [Nederlands](#clientbeheer)

The card is read-only by default. Client controls require **ha-tplink-card v1.5.0 or later**, [ha-deco v4.0.0 or later](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0), and a Home Assistant administrator account.

1. Edit the card and enable **Clientbeheer toestaan**. Keep the **Clients** section visible.
2. If Home Assistant manages several Deco meshes, choose the intended one under **Mesh-installatie**.
3. Open **Clientbeheer**. Choose the client and confirm before blocking. The card shows the result returned by Deco or an error.

For a YAML card, set `client_controls: true`. With multiple meshes, select the integration entry in the editor or set its exact `entry_id` in YAML. The card passes that entry to `tplink_deco.set_client_blocked` as `config_entry_id`.

If buttons are missing, check your admin account, whether the action exists, and whether the tracked client has a known MAC and belongs to the selected mesh. Known offline clients can also appear. Online/offline describes connectivity. The block result shown in the card reflects the last action verified by Deco from this card.

## Clientbeheer

De kaart is standaard alleen-lezen. Voor clientbeheer heb je **ha-tplink-card v1.5.0 of nieuwer**, [ha-deco v4.0.0 of nieuwer](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0) en een Home Assistant-beheerdersaccount nodig.

1. Bewerk de kaart en zet **Clientbeheer toestaan** aan. Laat het onderdeel **Clients** zichtbaar.
2. Beheer je meerdere Deco-meshes in Home Assistant, kies dan de juiste onder **Mesh-installatie**.
3. Open **Clientbeheer**. Kies het apparaat en bevestig een blokkade. De kaart toont de uitkomst van Deco of een foutmelding.

Gebruik in YAML `client_controls: true`. Kies bij meerdere meshes de installatie in de editor of geef de exacte `entry_id` op in YAML. De kaart geeft die installatie als `config_entry_id` mee aan `tplink_deco.set_client_blocked`.

Ontbreken de knoppen, controleer dan je beheerdersaccount, de beschikbaarheid van de actie en of het gevolgde apparaat een bekende MAC heeft en bij de gekozen mesh hoort. Ook bekende offline apparaten kunnen in de lijst staan. Online/offline geeft de verbinding aan. De blokkeeruitkomst op de kaart hoort bij de laatste actie die Deco voor deze kaart heeft bevestigd.
