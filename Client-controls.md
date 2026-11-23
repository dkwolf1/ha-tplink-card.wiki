# Client controls

[Home](Home) · [Nederlands](Clientbeheer)

The card is read-only by default. A Home Assistant administrator can enable blocking and renaming independently. The card uses Dutch labels in its editor and controls.

## Block or unblock a client

You need **ha-tplink-card v1.5.0 or later** and [ha-deco v4.0.0 or later](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0).

1. Enable **Clientbeheer toestaan** (allow blocking and unblocking) in the card editor or set `client_controls: true` in YAML. Keep the **Clients** section visible.
2. If you manage several meshes, pick the correct one under **Mesh-installatie** or set its exact `entry_id` in YAML.
3. Under **Clientbeheer** (client controls), select **Blokkeren** (block) or **Deblokkeren** (unblock). Confirm before blocking. The card shows the result reported by Deco or an error.

The card uses the client's verified MAC address and mesh entry for `tplink_deco.set_client_blocked`. Known offline clients are also eligible. The block result reflects the last action verified by Deco from this card.

## Rename a connected client

You need **ha-tplink-card v1.6.0 or later** and [ha-deco v4.1.0 or later](https://github.com/dkwolf1/ha-deco/releases/tag/v4.1.0) with the `tplink_deco.rename_client` action.

1. Enable **Deco-clients hernoemen toestaan** (allow renaming) in the editor or set `client_rename: true` in YAML. Keep **Clients** visible.
2. If you manage several meshes, select the correct one under **Mesh-installatie** or set its `entry_id` in YAML.
3. Under **Clientbeheer**, select **Hernoemen** (rename) next to a connected client. Enter a name of up to 32 UTF-8 bytes and select **Hernoemen bevestigen** (confirm).

The card verifies the client's mesh and MAC address. The name changes on the Deco and the entity ID stays the same. The card reports errors and displays the new name once Home Assistant reports it.

![Client rename dialog with a sample name and a confirmation button](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/v1.6.0/docs/screenshots/client-rename.png)

If the buttons are missing, check your administrator account, the selected mesh, and whether Home Assistant lists the corresponding action. For renaming, check that the client is connected.
