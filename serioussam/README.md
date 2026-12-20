# Serious Sam HD SDK

Bring Serious Sam HD: The First Encounter levels into MapCraft to study, rework or remake them, and build new levels in the same style.
The `serious` plugin (`plugins/serious`) reads the game's own `.gro` archives; Croteam's files stay in your install and are never copied into MapCraft.

## Setup

1. Install the SDK from File > SDK Manager…, which brings its plugin.
   In a MapCraft source checkout, `cargo xtask plugins` builds `serious.wasm` into `sdks/serioussam/plugins` instead.
2. Start a new map with the SDK and set its **Serious Sam HD folder** to the game's `Content/SeriousSamHD` folder, the one holding `All.gro`.
   A Steam install is found on its own.
3. Import a level with Plugins > Serious Sam HD > Import Level, which reads it straight from the archives.
   A `.wld` already pulled out of the archives also imports with File > Import > Serious Sam HD world, or by dropping it on the window.

## What works

- **Level architecture**: the level models (those under `Models/Levels`, and models built into the world) become brushes, one per flat patch: neighboring triangles that share a plane, a texture and a mapping merge into one convex brush 4 inches thick, extruded behind the surface.
  Textures line up as in the game.
  Fine decorative level models, whose patches average under a quarter of a square meter, come in as props instead.
- **Textures**: the game's color maps (DXT1, DXT3, DXT5 and uncompressed) show in the Materials panel, in folders following the game's own, such as `Textures/Levels/Karnak`.
- **Props**: every other model becomes a `prop_static` that shows the game's model with its textures.
  Stretched or mirrored props show at an even scale, and the Output panel counts them.
- **Moving brushes and touch fields** become `MovingBrush` and `TouchField` brush entities with their own geometry.
- **Lights** become `light`, `light_spot` and `light_environment` entities with their color, range and cone.
- **Entities**: enemies, spawners, items, triggers, doors, teleports, keys, messages, music, cameras, checkpoints and markers come in as point entities named after the game's classes, such as `Trigger` and `HealthItemM`, with their settings and their links to other entities by name.
  Spawners say which enemy they spawn (`enemy`, such as `Kleer`) and from which template.
  `fgd/serioussam.fgd` describes the common ones.
- **Units**: one map unit is an inch; the game's meters are multiplied by 39.37, and Z is up.

## What doesn't work yet

- Terrain heightmaps, water and fog volumes, decals, particles and the sky.
- Animated and skinned models show in their rest pose; only static meshes are read.
- Normal, specular and detail maps; materials show their color map only.
- Exporting back to a `.wld`: the game has no public level format to write.
- An import keeps at most 80,000 brushes; past that the remaining level models come in as props, and the Output panel says how many.
  Karnak, Luxor, Metropolis, the Moon Mountains, the Dunes and Hatshepsut reach it.

## Attribution

- Serious Sam, its levels, models and textures belong to Croteam and Devolver Digital.
  This SDK includes none of them; the plugin reads them from your own copy when it runs.
- The CTSEMETA container, world, mesh and texture layouts were implemented from the reverse-engineering notes of [SS2RS](https://github.com/Ihor-Ihorevych/SS2RS) (Apache-2.0) and from observing real files; entity settings follow the open Serious Engine 1 source (GPL-2.0), used only as a reference.
- `fgd/godot.fgd` is MapCraft's own set of the entities the MapCraft Godot addon builds.
