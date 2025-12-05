# MinecraftChess 3D Resource Pack

This resource pack contains 3D models for chess pieces used by the MinecraftChess plugin.

## Installation

### Client-Side Installation

1. Download or copy the `ChessResourcePack` folder
2. Navigate to your Minecraft directory:
   - **Windows:** `%APPDATA%\.minecraft\resourcepacks\`
   - **macOS:** `~/Library/Application Support/minecraft/resourcepacks/`
   - **Linux:** `~/.minecraft/resourcepacks/`
3. Place the entire `ChessResourcePack` folder (or zip file) into the `resourcepacks` directory
4. Launch Minecraft
5. Go to Options → Resource Packs
6. Find "MinecraftChess 3D Piece Models" and move it to "Selected"
7. Click "Done"
8. The resource pack should reload automatically (or press F3+T to force reload)

### Server-Side Setup (Optional)

Server administrators can configure automatic resource pack installation:

1. Package the resource pack as a zip file:
   ```bash
   cd ChessResourcePack
   zip -r ChessResourcePack.zip *
   ```

2. Host the zip file online (GitHub Releases, Dropbox, web server, etc.)

3. Generate SHA-1 hash:
   ```bash
   sha1sum ChessResourcePack.zip
   # or on macOS:
   shasum -a 1 ChessResourcePack.zip
   ```

4. Edit `server.properties`:
   ```properties
   resource-pack=https://your-url.com/ChessResourcePack.zip
   resource-pack-sha1=<hash from step 3>
   require-resource-pack=false
   resource-pack-prompt=Install the Chess 3D Models pack for the best experience!
   ```

5. Restart server

## Structure

```
ChessResourcePack/
├── pack.mcmeta                  # Resource pack metadata
├── README.md                    # This file
└── assets/
    └── minecraft/
        └── models/
            └── item/
                ├── paper.json   # Custom model data overrides
                └── chess/
                    └── default/
                        ├── pawn_white.json
                        ├── pawn_black.json
                        ├── knight_white.json
                        ├── knight_black.json
                        ├── bishop_white.json
                        ├── bishop_black.json
                        ├── rook_white.json
                        ├── rook_black.json
                        ├── queen_white.json
                        ├── queen_black.json
                        ├── king_white.json
                        └── king_black.json
```

## Model Files

### Currently Missing

The JSON model files in `assets/minecraft/models/item/chess/default/` need to be created by converting the SolidWorks files.

Follow the instructions in `MODEL_CONVERSION_GUIDE.md` to generate these files.

Once you have the 12 JSON files from the conversion process, place them in:
```
ChessResourcePack/assets/minecraft/models/item/chess/default/
```

### Placeholder Models

Until you complete the conversion, you can create simple placeholder models in Blockbench to test the system.

## Custom Model Data Mapping

The resource pack uses custom model data values to assign models to pieces:

| Piece  | Color | Custom Model Data |
|--------|-------|-------------------|
| Pawn   | White | 1000              |
| Pawn   | Black | 1001              |
| Knight | White | 1002              |
| Knight | Black | 1003              |
| Bishop | White | 1004              |
| Bishop | Black | 1005              |
| Rook   | White | 1006              |
| Rook   | Black | 1007              |
| Queen  | White | 1008              |
| Queen  | Black | 1009              |
| King   | White | 1010              |
| King   | Black | 1011              |

## Adding New Texture Sets

To add additional texture sets (e.g., medieval, modern):

1. Create a new folder: `assets/minecraft/models/item/chess/medieval/`
2. Add 12 model JSON files with different appearances
3. Update the plugin's `config.yml`:
   ```yaml
   render:
     texture-set: "medieval"
   ```
4. The plugin will automatically use the new path

## Troubleshooting

**Pieces appear as paper items in-game:**
- Resource pack not installed or not enabled
- Press F3+T to reload resource packs
- Check that pack is enabled in Minecraft settings

**Models look wrong or distorted:**
- Check that JSON files are valid
- Verify model scale in Blockbench (Display → head → Scale)
- Ensure particle texture is set in models

**Resource pack won't load:**
- Check `pack.mcmeta` format (must be valid JSON)
- Ensure pack_format is correct for your Minecraft version (15 for 1.20.4)
- Check for file permission issues

## Compatibility

- **Minecraft Version:** 1.20 - 1.20.4
- **Pack Format:** 15
- **Required Plugin:** MinecraftChess with 3D rendering support

## Credits

Chess piece models converted from SolidWorks CAD files.

## License

[Add your license here]
