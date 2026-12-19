# Quake III Arena SDK

Edit maps for id Software's Quake III Arena (1999) in MapCraft and play them in ioquake3.
The SDK holds the entity definitions and compile profiles; the `quake` plugin (`plugins/quake`) reads and writes `.map` files and reads the game's pk3 files.
Quake III Arena itself, its pk3 files, textures, shaders and models stay in your own install and are never copied into MapCraft.

## Setup

1. Install the SDK from File > SDK Manager…, which brings its plugin.
   In a MapCraft source checkout, `cargo xtask plugins` builds `quake.wasm` into `sdks/quake3/plugins` instead.
2. Get q3map2, the Quake 3 map compiler; any build works, such as the ones with [netradiant-custom](https://github.com/Garux/netradiant-custom/releases), NetRadiant or GtkRadiant.
   - netradiant-custom on Linux: unpack `netradiant-custom-<date>-linux-x86_64.7z`, run `./NetRadiant-Custom-x86_64.AppImage --appimage-extract`, and use `squashfs-root/usr/bin/q3map2.x86_64`.
   - netradiant-custom on Windows: unpack the zip and use `q3map2.exe`.
3. Get [ioquake3](https://ioquake3.org/), or build it from its source; any Quake 3 engine that takes `+set` and `+devmap` works.
4. Open the SDK in MapCraft and set its paths:
   - **Quake III Arena folder**: the folder holding `baseq3`, such as Steam's `steamapps/common/Quake 3 Arena`; Steam builds of MapCraft find it themselves.
   - **q3map2**: the program from step 2.
   - **Quake 3 engine**: the engine from step 3.

## What works

- **Textures and shaders** from the pk3 files in `baseq3` (later pk3s over earlier ones, loose files in `baseq3` over both), named as `.map` files name them, such as `base_wall/concrete`:
  - Every shader in `scripts/*.shader` and every TGA and JPEG under `textures/`, each in the Materials panel folder of its first path part.
  - A shader shows its editor picture (`qer_editorimage`), else the picture of its own name, else its first stage's picture, which is also the size q3map2 aligns textures by.
  - Tool shaders whose pictures only came with the original level editor, such as `common/caulk`, `common/clip` and `common/trigger`, show in flat colors of their own.
  - The browser shows small previews; a map's own textures load full size.
- **Entities**: the game's items, weapons, ammo, powerups, spawn points, movers, triggers, targets, capture the flag entities, `light`, `misc_model` and `func_group`, with q3map2's light and lightmap keys on the world, lights, models and groups.
- **Models**: items, weapons, flags and `misc_model` entities show their MD3 models (first frame, every surface with its shader's picture); the Models tab lists `models/mapobjects` and places them as `misc_model`.
- **Exporting `.map` files** (File > Export > Quake 3 map (brush primitives), and the first step of the compile profiles): Quake 3's brush primitives, which every q3map2 reads, keeping each face's texture alignment exactly; layers and groups become TrenchBroom `func_group` entities, which q3map2 merges into the world; trigger brushes get `common/trigger`.
  Brush primitives count in texels, so a texture missing from the game's files is sized 64 by 64, which may differ from q3map2's own guess.
- **Importing `.map` files** (File > Import > Quake map): Quake 3's own formats (axial faces with their content and surface flags, brush primitives `brushDef`) as well as Valve220 and Quake's.
  Brush primitive alignment is converted using each texture's size from the game.
- **Compiling**: "Compile" exports the map to a `build` folder beside it, runs q3map2's BSP, vis and light stages, and copies the BSP into `baseq3/maps`; "Build and play" then starts the engine on it with `+devmap`, cheats on.
- **Baked lighting in the Lit view**: while a view is Lit, "Bake lighting" runs q3map2's BSP and light stages (without vis) in the editor's bake folder shortly after each edit, and the view draws the compiled faces, curved patches included, with their lightmaps as ioquake3 shows them with its default overbright.
  Vertex lit surfaces and skies draw unlit.

## What doesn't work yet

- **Curved patches** (`patchDef2`) are left out of imports, with a count in the Output panel, since MapCraft's brushes cannot hold them.
- **Detail brushes**: content flags are not kept or written, so every brush is structural; large maps take longer in vis.
- **Team Arena** entities and its `missionpack` folder.
- **Model previews** ignore `modelscale_vec`, show weapons at their model's size though the game draws them half again as big, and show items as their main model only, such as a health item's cross without its sphere.
- **Shader effects**: textures show their editor picture, without animation, blending or skies.

## Attribution

- Quake III Arena and its pk3 files belong to id Software.
  This SDK includes none of them; the plugin reads them from your own copy when it runs.
- `logo.jpg` is Quake III Arena's Steam store header; the Quake III Arena logo is a trademark of id Software, used only to name the game this SDK is for.
- `fgd/quake3.fgd` is written for MapCraft.
  Entity names, keys and flag bits follow the game's code and q3map2, as any definition file for the game must; the descriptions are original.
- q3map2 (GPL) and ioquake3 (GPL) are separate programs you install yourself; the compile profiles only run them.
