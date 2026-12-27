# ark-save-prodder-maps

High-resolution aerial maps for **Shafty's Save Prodder**, a tool for reading ARK:
Survival Ascended save files.

The tool has topographic maps built in. The aerial maps are optional and much larger, so
they live here and download on demand instead of bloating the tool.

## Contents

Attached as [Release](../../releases) assets:

- `catalog.json` lists the available maps with their sizes and a SHA-256 per pack.
- `<MAP>.tar.gz` is one map's aerial pack: a tile pyramid and a display image.

The tool fetches a pack, checks it against the catalog's SHA-256, then unpacks it. No code
lives here.

## The maps

Astraeos is photographed top-down in the ASA DevKit. The rest are flown and stitched from
the game. The images are my own work. ARK: Survival Ascended is Studio Wildcard's; this is
unofficial and not affiliated with them.
