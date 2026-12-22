Welcome to the **melonJS wiki** — your guide to building 2D and 3D games with melonJS.

---

### Getting Started

New to melonJS? Start here:

```bash
npm create melonjs@latest my-game
cd my-game
npm run dev
```

* [FAQ](Frequently-Asked-Questions) — common questions and answers
* [Beginner Tutorial: Platformer Game](https://melonjs.org/tutorial/) — step-by-step guide to building your first game
* [create-melonjs](https://github.com/melonjs/melonJS/tree/master/packages/create-melonjs#readme) — what the command above runs: a 2D or 3D starter with TypeScript and Vite, plugins added with `npm create melonjs@latest add`, and an MCP server for a coding assistant
* [Live Examples](https://melonjs.github.io/melonJS/examples/) — interactive demos showcasing engine features

---

### Core Concepts

* [The Core Engine](MelonJS-Core) — game loop, states, and the Application class
* [Renderables](Renderables) — Renderable, Sprite, Text, and BitmapText
* [Container](Container) — scene graph, child management, and nesting
* [Adding and Managing Game Objects](Adding-and-maintaining-your-game-objects) — world container, z-ordering, object pool, persistence
* [Resources & Asset Loading](resources) — preloading images, audio, maps, and fonts

---

### Rendering

* [Rendering API](Rendering-API) — full API reference with Canvas 2D comparison, gradients, dashed lines, bezier curves, and more
* [Shader Effects](Shader-Effects) — 25 built-in, stackable post-processing effects on both GPU backends (bloom, glow, outline, dissolve, CRT scanlines, dither, palette swaps, …), optional HDR, writing your own (GLSL and/or WGSL bodies), screen-reading effects (`screen_texture` / `screen_uv` / `noise_uv`), custom mesh shaders, and preloading shaders as assets
* [API Documentation](https://melonjs.github.io/melonJS/) — auto-generated API docs

---

### Working in 3D

* [Working in 3D](Working-in-3D) — general concepts: `Camera3d` opt-in, conventions (Y-down + +Z forward), `Mesh` / OBJ rendering (retained on both GPU backends), instancing (`InstancedMesh`, and automatic instancing of meshes that share a model), lighting (`Light3d` — directional/ambient/point/spot), sprites + depth, and frame-rate-independent smoothing (`math.damp`). Worked example: AfterBurner showcase.
* [Loading & supported 3D assets](3D-Loading-and-Supported-Assets) — the asset pipeline (OBJ/MTL), and what's supported vs. not across geometry, materials/textures, animation, and lighting.
* [Loading glTF / GLB scenes](3D-Loading-glTF-and-GLB-Scenes) — import a whole Blender-authored scene (node graph, meshes, camera, lights, node animation, skinned characters) and place each node as a `Mesh`.
* [3D spatial queries](3D-Spatial-Queries) — `Sphere`, `world.adapter.querySphere`, `raycast3d`, and bulk frustum culling (`Camera3d.queryVisible`).
* [2.5D games (Paper Mario-style)](2.5D-Games) — perspective camera for depth, gameplay on a flat Z plane.

---

### Physics & Collision

* [Adding a Physics Body](Adding-a-Physic-Body-to-a-Renderable) — body, shapes, velocity, friction, and collision types
* [Collision Shapes](Shapes) — Rect, Ellipse, Polygon, Line, and RoundRect
* [Defining Collision Shapes in Tiled](How-to-define-world-collision-shapes-in-Tiled) — drawing collision layers in the Tiled map editor
* [Migrating to the Physics Adapter API](Migrating-to-the-Physics-Adapter-API) — moving from the legacy `new me.Body(this, shape)` pattern to the 19.5 declarative `bodyDef` + body method API (all on the built-in adapter)
* [Switching Physics Adapters](Switching-Physics-Adapters) — the matter, planck and Rapier adapters, switching while the game runs (`world.setAdapter()`), expected differences, porting checklist, recipes
* [BuiltinAdapter Quirks](BuiltinAdapter-Quirks) — SAT-specific behaviors that don't carry to other engines — patterns to avoid baking into code that might switch adapters later

---

### Debugging & Tools

* [Inspector](https://github.com/melonjs/melonJS/tree/master/packages/inspector-plugin) (`@melonjs/inspector-plugin`) — press **I** and the running game pauses into an editor view: the scene tree, the properties of what you click, a free view to move around (orbit in 3D), overlays for bounds, collision shapes, velocity and lights, a profiler, events, assets and your own debug actions. It also answers queries from a script (`inspector.query`), and from a coding assistant through the MCP server that comes with it
* [Debug panel](https://github.com/melonjs/melonJS/tree/master/packages/debug-plugin) (`@melonjs/debug-plugin`) — press **S** for a quick performance check: frame times, memory, object counts, hitboxes
* [Particle Editor](https://melonjs.github.io/melonJS/examples/particle-editor/) — tune a `ParticleEmitter` live in 2D or 3D, and copy the matching code or JSON
* [Agent skills](https://github.com/melonjs/melonJS/tree/master/packages/melonjs/skills) — 28 guides that teach AI coding assistants the engine, shipped in the `melonjs` package; in Claude Code, `/plugin marketplace add melonjs/melonJS`, or `npx skills add https://github.com/melonjs/melonJS/tree/master/packages/melonjs/skills` for other assistants

---

### Level Editors

* [Tiled Map Editor](https://www.mapeditor.org/) — orthogonal, isometric, staggered and hexagonal maps, loaded as `"tmx"` assets
* [Defining Collision Shapes in Tiled](How-to-define-world-collision-shapes-in-Tiled) — collision layers and shape types
* [LDtk](https://ldtk.io) — levels loaded from the `.ldtk` project file as the editor saves it, as an `"ldtk"` asset (melonJS 20.18 and later)
* [Sprite Fusion](https://www.spritefusion.com) — maps loaded from the exported `map.json` or `map.tmx`, as a `"spritefusion"` asset (melonJS 20.18 and later)
* [Blender](https://www.blender.org) and other glTF authoring tools (Maya, 3ds Max, Cinema 4D…) — a whole 3D scene exported as `.glb` or `.gltf` (meshes, materials, cameras, lights, animation), loaded with `level.load` like a Tiled map: see [Loading glTF / GLB scenes](3D-Loading-glTF-and-GLB-Scenes)

---

### Third-Party Tools

* [Using TexturePacker](How-to-use-Texture-Atlas-with-TexturePacker) — create and use texture atlases
* Other texture atlas tools — [Free Texture Packer](https://github.com/odrick/free-tex-packer), [Aseprite](https://www.aseprite.org) (JSON export, or the `.aseprite` file itself) and [spritesheet.dev](https://spritesheet.dev/) load the same way as a TexturePacker atlas; since melonJS 20.18, so does any tool that exports the TexturePacker ("JSON (Array)" or "JSON (Hash)") or Aseprite JSON layout
* [Using ShoeBox](ShoeBox) — texture atlases with the melonJS exporter settings
* [Using SpriteIlluminator](Using-SpriteIlluminator-for-Per-pixel-Lighting) — per-pixel sprite lighting with normal maps
* [Using PhysicsEditor](How-to-load-PhysicEditor-Shapes-into-your-project) — import complex collision shapes
* [Using Bitmap Fonts](How-to-generate-and-use-Bitmap-Font-in-melonJS) — generate and render bitmap fonts

---

### Platforms

* [Platforms](Platforms) — where melonJS runs, and how a game hands pausing, saving and sound to the platform
* [YouTube Playables](YouTube-Playables) — games inside the YouTube app and website
* [Facebook Instant Games](Facebook-Instant-Games) — games inside Facebook, and from Messenger
* [Poki](Poki) — games on poki.com
* [CrazyGames](CrazyGames) — games on crazygames.com and the CrazyGames app
* [WeChat Mini Games](WeChat-Mini-Games) — games inside WeChat
* [Capacitor (iOS & Android)](Capacitor) — native apps
* [Cordova (iOS & Android)](Cordova) — native apps, the older way
* [Nintendo Switch (nx.js)](Nintendo-Switch) — Switch homebrew, experimental
* [Web Workers](Web-Workers) — drawing from a worker thread, experimental

---

### Community & Resources

* [Discord](https://discord.gg/aur7JMk) — chat with the melonJS community
* [Made with melonJS](made-with-melonJS) — games and demos built with melonJS
* [Upgrade Guide](Upgrade-Guide) — API changes between versions
* [Upgrading to melonJS 2](Upgrading-to-melonJS-2) — migrating from ES5/Legacy to ES6 classes
* [Contributing](https://github.com/melonjs/melonJS/blob/master/CONTRIBUTING.md) — how to contribute to melonJS

---

### Tutorials

* [Beginner Tutorial: Platformer Game](https://melonjs.org/tutorial/)
* [Space Invaders with ConfigCat](https://hackernoon.com/space-invaders-meet-configcat-and-melonjs)
* [Building a Typing Game](https://blog.bitsrc.io/writing-a-typing-game-with-melonjs-ef0dd42f37bf)

---

### Learning JavaScript

* [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) — comprehensive reference by Mozilla
* [Eloquent JavaScript](https://eloquentjavascript.net/) — free online book
