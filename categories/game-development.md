# Game Development

Engine add-ons and libraries for building games: physics, worlds, effects, and the AI that moves through them. Chosen with Godot work in mind, plus engine-agnostic C++ libraries that the big studios also use.

## Physics

| Repository | What it is and why it's useful |
| --- | --- |
| [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics) | A multi-core rigid body physics and collision library in C++, used in Horizon Forbidden West and Death Stranding 2. Godot 4.4 and later ship it as a built-in physics engine, so it is the reference for how bodies, shapes, and constraints behave. |

## Worlds and terrain

| Repository | What it is and why it's useful |
| --- | --- |
| [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D) | A high-performance, editable terrain system for Godot 4. Useful for large sculpted landscapes with texture painting, holes, and foliage, without writing a terrain renderer. |
| [Zylann/godot_voxel](https://github.com/Zylann/godot_voxel) | Voxel Tools, a voxel module for Godot. Useful for destructible or procedurally generated worlds, with blocky or smooth meshing and level of detail. |

## Effects

| Repository | What it is and why it's useful |
| --- | --- |
| [effekseer/Effekseer](https://github.com/effekseer/Effekseer) | A particle effects tool and runtime with plugins for Godot, Unity, Unreal, and custom engines. Useful for authoring explosions, magic, and impacts in a dedicated editor and playing them in-game. |

## AI and navigation

| Repository | What it is and why it's useful |
| --- | --- |
| [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation) | The industry-standard navigation mesh toolset: Recast builds walkable meshes and Detour finds paths across them. Godot's and other engines' navigation is built on it, so it is the reference when agents need to reroute around a changed level. |
