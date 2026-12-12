# Make clothing for Dramnox Outfits

Dramnox Character Studio exports your clothing as a pack containing a manifest and your models. The Windows app combines all detected packs and builds the mod using the player's local No Man's Sky files. Players can install the finished pack without Blender.

## Set up Blender

1. Install Blender 5.2. Download and extract the [Dramnox Outfits Windows beta](https://github.com/Dramnox/dramnox-outfits/releases/tag/v1.3-beta) outside the game folder.
2. Download [Dramnox Character Studio 0.1.0](https://github.com/Dramnox/dramnox-outfits/releases/download/v1.3-beta/Dramnox-Character-Studio-0.1.0.zip). In Blender, open **Edit → Preferences → Add-ons → Install from Disk**, select the ZIP, and enable **Dramnox Character Studio**.
3. In the 3D Viewport, press **N** and open **NMS Wardrobe → Dramnox Creator Kit → Export Pack**.

The add-on supplies the exporter. Use your own Anomaly fitting reference in the stock rest pose. Keep that reference out of the pack you share.

## Fit and export your model

- **Hats and glasses.** Fit the accessory on the Anomaly's head in its rest pose. Select your accessory meshes in Object Mode and enable **Use Selected Meshes**, or choose a prepared GLB. For an accessory GLB, choose the model space that matches its orientation.
- **Pants or joggers.** Fit one mesh with one material on the stock Anomaly. Export it in raw NMS model space with a base color factor on the material. Select **Pants or joggers** and choose **Stock Boots** for a tucked hem or **Sneakers** for a cuff that rests on the shoe collar. The builder weights the mesh to the hip, knee, and ankle.
- **Shirts, hoodies, and techwear cargos.** Select **Techwear shirt template**, **Vex hoodie template**, or **Techwear cargo template**. Prepare a GLB with one mesh, one material, and UVs. Use the matching bundled GLB under the player app's `packs` directory as a local guide to alignment, pose, and proportions. These fitters expect a garment prepared for the selected template. A substantially different cut may require a new fit profile in the framework.
- **Sneakers.** Prepare one GLB per shoe in raw NMS model space with one mesh, one material, UVs, and normals per shoe. The left shoe sits at negative X and the right shoe at positive X.

In raw NMS model space, the exported GLB is Y-up and the character faces negative Z. The **Blender / glTF** accessory option expects the character to face positive Z in the exported GLB. Check orientation when comparing a new item against a reference.

Use indexed triangles and embed any textures as PNG or JPEG. Keep each material at or below 65,535 exported vertices, including UV seam splits.

Choose the item type and model files, enter the item and pack names, IDs, author, and version, then select an existing output directory and click **Export Pack**. Add a square PNG if you want an in-game menu icon. Use a unique pack ID with lowercase letters, digits, and underscores. Item IDs start with a letter and use uppercase letters and digits. The exporter shows the length limit for each item type. Keep published item IDs stable so existing outfits can still find them.

## Test it in No Man's Sky

1. Copy the exported pack folder into `packs` next to `Dramnox Outfits.exe`. The folder should contain `dramnox_pack.json` and `models/`.
2. Close No Man's Sky, click **Refresh** in the Windows app, and confirm your pack is listed. Click **Build & Install** to build it alongside the other detected packs.
3. Open the Appearance Modifier and equip your item. Test it with the pieces you expect people to wear together. Check shoulder movement for tops and knee movement and cuff clearance for pants. Save and reload once to confirm the item stays equipped.

## Share your pack

ZIP the exported pack folder with the models and artwork you have permission to distribute. Link to the [official Dramnox Outfits download](https://github.com/Dramnox/dramnox-outfits/releases) so players can install the framework and build with your pack.

If you get stuck, [open an issue](https://github.com/Dramnox/dramnox-outfits/issues/new) with the item type, game version, and the step where you ran into trouble. For fit problems, include an in-game screenshot if you can.
