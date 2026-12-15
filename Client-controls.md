# Client controls

[Home](Home) · [Nederlands](Clientbeheer)

The card is read-only by default. A Home Assistant administrator can enable blocking and renaming independently. The English labels below are available from card version 1.7.0.

## Find clients by name, MAC or IP

Starting with **ha-tplink-card v3.2.0**, select **Find clients** under **Client activity**. Search by name, MAC or IP address and filter by Deco or connection type. Select a linked Deco to open its details.

The directory shows the last addresses reported by Home Assistant and a dash for missing values. If you have several meshes, select the intended **Mesh installation** in the card editor. Enabled client actions also appear in results when the existing administrator and integration requirements are met.

## DHCP reservations

With card v3.4.0 and [ha-deco v4.7.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.7.0), **Find clients** shows **Reserved IP** separately from **Current IP** for clients with a reported reservation. Enable **Show DHCP reservation count** to see the reported total in the main Deco’s details. An explicit zero is shown when the integration reports zero.

To make changes, enable experimental DHCP reservation writes in the integration and **Allow DHCP reservations** in the card editor. Only Home Assistant administrators can use these controls. The Deco must be serving DHCP in router mode. Open a client’s details to select **Reserve IP** or **Remove reservation**. Removal requires the action available in [ha-deco v4.8.0](https://github.com/dkwolf1/ha-deco/releases/tag/v4.8.0). These actions can briefly interrupt Wi-Fi. After removal, the client can keep its current IP until the lease renews.

## Block or unblock a client

You need **ha-tplink-card v1.5.0 or later** and [ha-deco v4.0.0 or later](https://github.com/dkwolf1/ha-deco/releases/tag/v4.0.0).

1. Enable **Allow blocking and unblocking clients** in the card editor or set `client_controls: true` in YAML. Keep the **Clients** section visible.
2. If you manage several meshes, pick the correct one under **Mesh installation** or set its exact `entry_id` in YAML.
3. Under **Client controls**, select **Block** or **Unblock**. Confirm before blocking. The card shows the result reported by Deco or an error.

The card uses the client's verified MAC address and mesh entry for `tplink_deco.set_client_blocked`. Known offline clients are also eligible. The block result reflects the last action verified by Deco from this card.

## Rename a connected client

You need **ha-tplink-card v1.6.0 or later** and [ha-deco v4.1.0 or later](https://github.com/dkwolf1/ha-deco/releases/tag/v4.1.0) with the `tplink_deco.rename_client` action.

1. Enable **Allow renaming Deco clients** in the editor or set `client_rename: true` in YAML. Keep **Clients** visible.
2. If you manage several meshes, select the correct one under **Mesh installation** or set its `entry_id` in YAML.
3. Under **Client controls**, select **Rename** next to a connected client. Enter a name of up to 32 UTF-8 bytes and select **Confirm rename**.

The card verifies the client's mesh and MAC address. The name changes on the Deco and the entity ID stays the same. The card reports errors and displays the new name once Home Assistant reports it.

![English client rename dialog with a sample name and a confirmation button](https://raw.githubusercontent.com/dkwolf1/ha-tplink-card/v1.7.0/docs/screenshots/client-rename-en.png)

If the buttons are missing, check your administrator account, the selected mesh, and whether Home Assistant lists the corresponding action. For renaming, check that the client is connected.
