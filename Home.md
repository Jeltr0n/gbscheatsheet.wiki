# Colors
## Color Index / #HEX code / Name
- 0 #e0f8cf    White
- 1 #86c06c    Light Green
- 2 #306850    Dark Green (for BG only)
- 3 #071821    Black
- 2 #65ff00    Transparent for SPRITES (replaces color #2 in sprite palette)
- X #FF00FF    Transparent for VARIABLE WIDTH FONTS (must occupy entire vertical column of pixels)

- MAX of one 4 color palette per tile in GBC mode.
- MAX of 8 BG Palettes per scene. The 8th palette is also used as the UI palette so if you use it for the BG, you have to use the same palette for text boxes.
- MAX of 8 sprite palettes per scene. Sprites use one palette each but metasprites do not need to be composed of only one sprite palette. Sprite palettes are shared across all sprites so sprites composed using the same sprite palette slot will conflict with each other if they are supposed to be different colors.

# Palettes
Default DMG sprite palettes can be changed with this [PLUG-IN](https://github.com/Y0UR-U5ERNAME/gbs-plugin-collection?tab=readme-ov-file#set-palette-colors-plugin-not-updated-for-31-yet-for-gbc)
- OBJ0: 0,1,3
- OBJ1:0,2,3

All sprite art should use colors 0,1,3 & Transparent for their sprite sheets regardless of the desired final color. 

# Sprites
- A sprite is 2 tiles stacked on top of each other (8 x 16px)
- A metasprite is created in the sprite editor using sprites.
- MAX of 10 sprites can be shown per row. After that, they will not be visible.
- MAX of 38 sprites can be shown on screen at the same time. More than that can crash your game.
- MAX of 96 sprites can be stored in VRAM for bgs of 128 tiles or less. As your background tile count increases, your available sprite count decreases. A background with 192 tiles leaves 64 tiles for sprites.

# Backgrounds
Tile Limitations
 Logo scene- 360 BG tiles, 24 sprites for  Dialog boxes can not be used, Tiles CAN be swapped to add text though.
