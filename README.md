# Rubinot Sprites

Sprite assets from Rubinot (OpenTibia server, 13.10 client), exported from the client's `.spr` into individual PNGs.

Most files are sheets, not single frames. Dimensions are multiples of the 32×32 base tile, so animation sits inside the same image. An outfit at 256×576 is a 4×9 grid of 64×64 cells, and effects are tall strips of stacked frames.

| Folder | Files | Size | Common size |
|---|---|---|---|
| itens | 48,987 | 109 MB | 32×32 |
| effects | 330 | 3.2 MB | 32×256 |
| outfits | 1,841 | 174 MB | 256×576 |
| missiles | 85 | 0.2 MB | 96×96 |

17,241 items, 992 outfits, 386 effects and 123 missiles were empty and were not included.

Names carry the sprite id from the `.dat`, zero-padded, so they sort the way you'd expect: `item_00100.png`, `outfit_02831.png`, `effect_0001.png`, `missile_001.png`.

Folders on GitHub cap at 1,000 files, split by id range (`itens/00000-00999/`, `outfits/02000-02999/`). `effects` and `missiles` stay flat at 330 and 85.

The PNGs are bare: `IHDR`, `IDAT`, `IEND` and nothing else.

Tibia and all related names, characters, and assets are trademarks and copyrights of CipSoft GmbH.
