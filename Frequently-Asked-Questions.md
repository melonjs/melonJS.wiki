## Table of Contents
1. [How to get started with melonJS](#getting_started)
2. [How to optimize your game for performance](#optimization)
3. [How to package your game for desktop or mobile](#packaging)
4. [How to access object properties from another object](#property_access)
5. [How to use the object pooling feature](#object_pooling)
6. [Handling pointer events on overlapping objects](#overlapping_touches)
7. [Using form inputs in your game](#form_inputs)
8. [Resolving collisions properly](#collisions)
9. [How do I start a melonJS game? (and what happened to video.init()?)](#application)
10. [How to choose between the WebGPU, WebGL and Canvas renderers](#renderer_choice)
11. [How to handle screen resize and scaling](#scaling)
12. [How to debug my game](#debugging)
13. [How to load and switch between levels](#levels)

***

### <a name="getting_started"></a> **1. How to get started with melonJS:**

The fastest way to create a new game:

```bash
npm create melonjs@latest my-game
cd my-game
npm run dev
```

It asks whether the game is 2D or 3D, installs its dependencies, and leaves you with a project that runs, with TypeScript, Vite and the [inspector](https://github.com/melonjs/melonJS/tree/master/packages/inspector-plugin) (press **I** in the game). See the [create-melonjs README](https://github.com/melonjs/melonJS/tree/master/packages/create-melonjs#readme) for its options, or follow the [Platformer Tutorial](https://melonjs.org/tutorial/).

For a minimal setup without scaffolding:

```javascript
import { Application, Text } from "melonjs";

const app = new Application(800, 600, {
    parent: "screen",
    scale: "auto",
});

// mandatory since 20.0 — builds the renderer and appends the canvas
await app.init();

app.world.addChild(new Text(400, 300, {
    font: "Arial",
    size: 48,
    textAlign: "center",
    text: "Hello World!",
}));
```

***

### <a name="optimization"></a> **2. How to optimize your game for performance:**
  * Use [Object Pooling](#object_pooling) to reduce memory usage by reusing objects and lowering garbage collection pressure.
  * Use a [Texture Atlas](How-to-use-Texture-Atlas-with-TexturePacker) to batch draw calls. Texture sizes don't need to be power-of-two, but keeping them reasonable helps GPU memory.
  * Avoid using `Text` extensively during gameplay — prefer `BitmapText`, especially on the GPU renderers (WebGPU and WebGL 2).
  * The game resolution directly impacts performance. Try lowering the resolution in your Application constructor.
  * If you use TexturePacker, [disable](http://www.codeandweb.com/texturepacker/documentation#layout) texture rotation, as it forces extra rotation calculations when drawing sprites.
  * Use PNG images with alpha channel instead of the "transparent color" setting in Tiled tilesets.
  * For tile layers with very few tiles, avoid pre-rendering — sparse layers draw faster dynamically.
  * On WebGPU and WebGL 2, Tiled tile layers (orthogonal, isometric, staggered and hexagonal) are drawn on the GPU, one draw per layer however many tiles are in view, so a large map costs little on the main thread.
  * In 3D, draw many copies of one model as one: meshes that share a model and a material are grouped into one instanced draw automatically (`autoInstancing`, on by default), and an [`InstancedMesh`](Working-in-3D#drawing-one-mesh-many-times-instancedmesh) draws thousands of copies in a single draw call.
  * Use radians directly for rotation angles instead of converting from degrees. A full turn is `Math.PI * 2`, a half turn is `Math.PI`, a quarter turn is `Math.PI * 0.5`.
  * Try a lower fps rate — does your game really require 60fps?
  * Use the [inspector](#debugging)'s profiler (frame times, draw calls, cost by class) or the Chrome DevTools Performance profiler to locate bottlenecks.

***

### <a name="packaging"></a> **3. How to package your game for desktop or mobile:**

**Desktop:**
  * [Electron](https://www.electronjs.org/) — a popular Chromium-based wrapper for packaging web apps as native desktop applications (Windows, Mac, Linux).
  * [Tauri](https://tauri.app/) — a modern, lightweight alternative to Electron using the system's native webview.
  * [NW.js](https://nwjs.io) — a similar alternative, originally known as Node-Webkit.

**Mobile:**
  * [Capacitor](Capacitor) — modern native runtime by the Ionic team; recommended for new projects, with melonJS-specific glue via `@melonjs/capacitor-plugin`.
  * [Cordova](Cordova) — Apache's original WebView-wrapper; still maintained but in low-maintenance mode (use Capacitor for new projects).
  * [Progressive Web App (PWA)](https://web.dev/progressive-web-apps/) — add a manifest and service worker to make your game installable from the browser.

**Game platforms:**
  * [YouTube Playables](YouTube-Playables) — games played inside the YouTube app and website.
  * [Facebook Instant Games](Facebook-Instant-Games) — deploy directly to the Facebook gaming platform.
  * [Poki](Poki) and [CrazyGames](CrazyGames) — web game portals.
  * [WeChat Mini Games](WeChat-Mini-Games) — deploy to WeChat's mini game platform.
  * [Nintendo Switch (nx.js)](Nintendo-Switch) — JavaScript homebrew on the Switch (experimental).

The [Platforms](Platforms) page compares them all and covers what they have in common.

***

### <a name="property_access"></a> **4. How to access object properties from another object:**
  * Get a reference to the target object using `app.world.getChildByName()`:

```javascript
// In your Stage's onResetEvent(app)
const player = app.world.getChildByName("player")[0];

// Then use it anywhere
const playerPos = player.pos;
player.doSomething();
```

  * `getChildByName()` returns an array — if you have one player object, it will be the first element.
  * **Call it once and store the reference** — don't call it every frame.

***

### <a name="object_pooling"></a> **5. How to use the object pooling feature:**

Object Pooling reduces the overhead of frequently creating and destroying objects (like bullets or particles). Instead of creating new instances each time, objects are recycled from a pool.

Create a pool with [`createPool()`](https://melonjs.github.io/melonJS/functions/createPool.html) (do this once, e.g. in your game setup). It builds a new object when the pool is empty, and calls `reset` with the same arguments when it hands out a recycled one:

```javascript
import { createPool } from "melonjs";

const laserPool = createPool((x, y) => {
    const instance = new LaserEntity(x, y);
    return { instance, reset: (x, y) => instance.onResetEvent(x, y) };
});
```

`onResetEvent()` must restore everything the object's lifetime changes (position, velocity, alpha, animation…), or a recycled object carries it into its next use.

Then take instances from the pool instead of using `new`:

```javascript
const myLaser = laserPool.get(this.pos.x, this.pos.y);
app.world.addChild(myLaser, 3);
```

When the object is removed from the world, it's automatically returned to the pool it came from. Call `laserPool.release(obj)` yourself only for an object that was never added to the world.

> Note: the older `pool.register()` / `pool.pull()` API is deprecated since 18.0 and no longer returns an object to its pool on removal. To let a Tiled or LDtk map create objects of your class, register it with [`registerObjectClass()`](https://melonjs.github.io/melonJS/functions/registerObjectClass.html).

***

### <a name="overlapping_touches"></a> **6. Handling pointer events on overlapping objects:**

When multiple objects overlap on screen, pointer events can conflict. A common example is registering events on the viewport rect from multiple objects.

The recommended approach is to register the event in a single top-level object and delegate using the event system:

```javascript
import { input, event } from 'melonjs';

// Register once in a top-level object (e.g. in onResetEvent(app))
input.registerPointerEvent("pointerdown", app.viewport, (e) => {
    event.emit("pointerdown", e);
});

// Listen from any object
event.on("pointerdown", this.onPointerDown, this);

// Clean up when done
event.off("pointerdown", this.onPointerDown, this);
```

***

### <a name="form_inputs"></a> **7. Using form inputs in your game:**

You can overlay native HTML form elements on top of the melonJS canvas. This gives you built-in keyboard handling, focus management, copy/paste, and mobile virtual keyboard support.

```javascript
class TextInput extends Renderable {
    constructor(x, y, type, maxLength) {
        super(x, y, maxLength * 10, 20);

        this.input = document.createElement("input");
        this.input.type = type;
        this.input.style.position = "absolute";
        this.input.style.left = `${x}px`;
        this.input.style.top = `${y}px`;
        this.input.style.zIndex = "2";

        if (type === "text") {
            this.input.maxLength = maxLength;
        }

        this.parentApp.getParentElement().appendChild(this.input);
    }

    getValue() {
        return this.input.value;
    }

    destroy() {
        this.input.remove();
        super.destroy();
    }
}
```

Position the parent element with `position: relative` so the inputs align with the canvas:

```css
#screen {
    position: relative;
}
```

***

### <a name="collisions"></a> **8. Resolving collisions properly:**

melonJS uses a dynamic bounding volume hierarchy (BVH) to find what may collide, then AABB tests and SAT (Separating Axis Theorem) for collision detection — giving both accuracy and performance.

**Collision detection vs. collision response:**

Detection tells you *if* two objects overlap. Response determines *what happens* — does the object stop, bounce, pass through, trigger an event?

In melonJS, collision responses are handled in the `onCollision` callback:

```javascript
onCollision(response, other) {
    // return true to apply the collision response (solid)
    // return false to ignore it (pass-through, trigger only)
    if (other.body.collisionType === collision.types.ENEMY_OBJECT) {
        this.takeDamage();
        return false; // don't stop movement
    }
    return true; // solid collision
}
```

**Common gotchas:**

* **Fast-moving objects** can pass through thin walls if their velocity exceeds the wall thickness in a single frame. Consider using thicker collision shapes or limiting maximum velocity.

* **Corner collisions** can cause unexpected "bumping" perpendicular to momentum. This happens because SAT uses the shortest overlap depth as the response vector, which may not align with the direction of movement.

* **Internal edges** between adjacent collision shapes can cause objects to get stuck. Use larger, merged collision shapes when possible instead of many small adjacent ones.

***

### <a name="application"></a> **9. How do I start a melonJS game? (and what happened to video.init()?)**

Starting a game is **two steps**: construct the `Application`, then `await` its `init()`.

```javascript
import { Application } from "melonjs";

const app = new Application(800, 600, {
    parent: "screen",
    scale: "auto",
});

// mandatory since 20.0 — builds the renderer, appends the canvas,
// and starts the game loop
await app.init();
```

**Why is it asynchronous?** A WebGPU device cannot be acquired synchronously, and WebGPU is the first backend `video.AUTO` negotiates since 20.0. `init()` still resolves without suspending on the WebGL and Canvas backends. Two consequences worth knowing:

* Renderer failures now surface as a **rejection of `init()`** rather than a constructor throw — `catch` it if you want to show a "your browser is not supported" message.
* `app.destroy()` is **terminal**: a destroyed application cannot be re-initialized (construct a new one instead), and calling `init()` twice on a live app is a warned no-op.

**What about `video.init()`?** It was the legacy entry point and is **removed in 20.0** (deprecated since 18.3). Replace it with the two-step form above; note the failure mode differs — `video.init()` returned `false` when the canvas could not be created, whereas `app.init()` rejects. `video.renderer` is gone too: use `app.renderer`.

Key benefits of `Application`:
* **Explicit ownership** — `app.renderer`, `app.world`, `app.viewport` are all on the instance
* **Clean lifecycle** — `app.destroy()` properly cleans up for SPA/React environments
* **Stage integration** — `onResetEvent(app)` and `onDestroyEvent(app)` receive the app instance
* **No globals needed** — access the app from any renderable via `this.parentApp`

***

### <a name="renderer_choice"></a> **10. How to choose between the WebGPU, WebGL and Canvas renderers:**

```javascript
import { Application, video } from "melonjs";

// Auto-negotiate the best available backend: WebGPU → WebGL 2 → Canvas
const app = new Application(800, 600, { renderer: video.AUTO });
await app.init();

// Or force one — init() rejects if it is unavailable (never substitutes)
new Application(800, 600, { renderer: video.WEBGPU });
new Application(800, 600, { renderer: video.WEBGL });
new Application(800, 600, { renderer: video.CANVAS });
```

The rendering API is identical on all three backends — your game code doesn't change. Since 20.0 the default `video.AUTO` prefers **WebGPU**, then WebGL 2, then Canvas; the two GPU backends render the entire engine feature set identically (sprites, shader effects, lights, meshes, `Camera3d`, GPU tilemaps), while Canvas remains the universally-available fallback without the GPU-only features. For 3D, target a GPU backend: a `Camera3d` scene does not draw on Canvas, and a mesh under a 2D camera only draws there as a last resort (CPU-projected, unlit). You can also force a backend for a single run with the `#webgpu` / `#webgl` / `#canvas` URI fragment.

Code that needs to know what it actually got should read the capability flags (`renderer.type`, `renderer.shaderLanguage`, `renderer.supportsDepthBuffer`, …) rather than sniff the class. See the [Rendering API](Rendering-API) page for the full API reference and the flag table.

***

### <a name="scaling"></a> **11. How to handle screen resize and scaling:**

melonJS handles scaling automatically. Set the `scale` and `scaleMethod` options:

```javascript
const app = new Application(800, 600, {
    parent: "screen",
    scale: "auto",           // auto-scale to fit the parent element
    scaleMethod: "flex-width" // stretch width, keep height
});
await app.init();
```

Available `scaleMethod` values:
* `"fit"` — scale to fit inside the parent, maintaining aspect ratio (letterboxed)
* `"fill-min"` / `"fill-max"` — scale to fill the parent, cropping excess
* `"flex"` / `"flex-width"` / `"flex-height"` — stretch one or both axes to fill
* `"stretch"` — stretch to fill without maintaining aspect ratio

***

### <a name="debugging"></a> **12. How to debug my game:**

A game made with `npm create melonjs` has the inspector already: press **I** (see below). In such a game, `npm create melonjs@latest add debug` adds the debug panel too, and registers it.

In any other game, install the official [debug plugin](https://www.npmjs.com/package/@melonjs/debug-plugin):

```bash
npm install @melonjs/debug-plugin
```

```javascript
import { DebugPanelPlugin } from "@melonjs/debug-plugin";
import { plugin } from "melonjs";

plugin.register(DebugPanelPlugin, "debugPanel");
```

Press **S** to toggle the debug panel, which shows:
* FPS and frame timing
* Object counts and memory
* Collision shapes and bounding boxes
* Velocity vectors
* The broadphase's boxes

The debug panel is the quick performance check. To look deeper, add the [inspector](https://github.com/melonjs/melonJS/tree/master/packages/inspector-plugin) (`@melonjs/inspector-plugin`): press **I** and the game pauses into an editor view, with the scene tree, the properties of whatever you click, a free view to move around the level (or orbit a 3D scene), overlays, a profiler, the events and the loaded assets. Its query API and MCP server give the same information to a test script or a coding assistant.

```javascript
import { InspectorPlugin } from "@melonjs/inspector-plugin";
import { plugin } from "melonjs";

plugin.register(InspectorPlugin, "inspector");
```

You can also use Chrome DevTools Performance profiler, and `console.log` within `update()` or `draw()` methods.

***

### <a name="levels"></a> **13. How to load and switch between levels:**

Use [Tiled](https://www.mapeditor.org/) to create your levels, then load them in your Stage. `level.load()` works the same way for an [LDtk](https://ldtk.io) project, a [Sprite Fusion](https://www.spritefusion.com) map or a glTF / GLB 3D scene:

```javascript
import { level, Stage } from "melonjs";

class PlayScreen extends Stage {
    onResetEvent(app) {
        level.load("map1");
    }
}
```

To switch levels:

```javascript
// Switch to a different state (which loads a different level)
state.change(state.PLAY, { level: "map2" });

// Or reload the current level
level.reload();
```

Assets (images, TMX maps, audio) must be preloaded before use:

```javascript
import { loader } from "melonjs";

loader.preload(resources, () => {
    // assets are ready, start the game
    state.change(state.PLAY);
});
```
