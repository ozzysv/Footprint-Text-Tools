# KiCad IPC plugin Footprint Text Tools
![KiCad](https://img.shields.io/badge/KiCad-10-blue)
![Version](https://img.shields.io/badge/version-1.0-green)
![API](https://img.shields.io/badge/API-IPC-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

Edit footprint text in batches in the **KiCad 10 PCB Editor**. Set different sizes and layers for references, values, free text and a custom field, then apply the changes to selected footprints or the entire board.

**Version 1.0** · Testing release · KiCad IPC API · [Download](https://github.com/ozzysv/Footprint-Text-Tools/releases) · [Report an issue](https://github.com/ozzysv/Footprint-Text-Tools/issues)

<img src="example.webp" alt="Footprint Text Tools" width="400">

## Installation

1. Download `Footprint-Text-Tools-1.0.zip` from [Releases](https://github.com/ozzysv/Footprint-Text-Tools/releases). Choose the plugin package rather than GitHub’s automatically generated source archive.
2. Open **Plugin and Content Manager** in KiCad, select **Install from File** and choose the ZIP.
3. Enable the IPC API in KiCad preferences. Open a board in the PCB Editor and launch **Footprint Text Tools** from the toolbar.

## Quick start

To make the reference designators on several footprints 1 mm tall while leaving their values unchanged, follow these steps.

1. Select the footprints in the PCB Editor and open **Footprint Text Tools**.
2. Leave **Only process selection** checked. Check **Reference** and **Size**.
3. In the **Reference** column, set **Width** and **Height** to 1.0 mm and **Thickness** to 0.20 mm.
4. Leave **Layer** and **Text alignment** unchecked, then click **OK**.

KiCad groups the edits into one undo operation. To apply changes across the **entire board**, clear **Only process selection**.

## Choosing text

| Column | What it edits |
| --- | --- |
| Reference | Reference designators such as R12 or U3 |
| Value | Component values such as 10k or 100nF |
| Other | Free text inside footprints, excluding fields and text boxes |
| Custom field dropdown | An existing field such as MPN or Manufacturer |

For one footprint, the dropdown lists its custom fields. For multiple footprints, it lists only field names shared by all of them. The values can differ. **No fields** means there are no footprints in scope or no common custom fields. The plugin never creates missing fields.

## Editing options

- **Size** sets width, height and stroke thickness in millimetres independently for each checked column.
- **Layer** moves text to the front or back silkscreen, fabrication or copper layer.
- **Text alignment** places the text anchor at the centre of the footprint bounds or the midpoint of an edge. **Left** and **Right** follow the current board view, including mirrored views.
- **Offset (mm)** measures from the footprint edge, excluding text. Zero places the anchor on the edge. Positive values move it outward and negative values move it inward. Reapplying the same offset does not add another shift. **Center** ignores the offset.
- **Hide selected fields** hides checked reference, value and custom fields. Free text in **Other** remains visible.

When aligning several text types at once, their anchors share the same position. Apply different positions in separate passes to avoid overlap.

## Saved preferences

After you click **OK**, the plugin remembers the custom field name, all twelve size values and the offset. Checkboxes, layer choices and alignment return to their defaults each time you open the dialog.

## Origin and license

This project is an independent fork of [kicad-text-postion-size](https://github.com/HaydenHu/kicad-text-postion-size) by HaydenHu.

Sergiy Ozymok modified the plugin on 20 December 2026. Changes include the IPC API port, redesigned dialog, layer selection, shared custom fields, positioning in mirrored views, persistent preferences and multiple toolbar icon sizes.

Modifications copyright (C) 2026 Sergiy Ozymok. Distributed under the [GNU General Public License, version 3](LICENSE), without warranty.
