melonJS manages the game loop for you, giving you update and draw calls to work with. The entry point is the [Application](https://melonjs.github.io/melonJS/classes/Application.html) class, which initializes the renderer, creates the game world and viewport, and starts the game loop.

## States

melonJS provides named states to manage different views (menu, gameplay, game over, etc.), used in conjunction with [Stage](https://melonjs.github.io/melonJS/classes/Stage.html):

| name | index |
|------|-------|
| LOADING | 0 |
| MENU | 1 |
| READY | 2 |
| PLAY | 3 |
| GAMEOVER | 4 |
| GAME_END | 5 |
| SCORE | 6 |
| CREDITS | 7 |
| SETTINGS | 8 |

You can define custom states as well. Each state is associated with a `Stage` instance:

```javascript
import { state, Stage } from "melonjs";

class PlayScreen extends Stage {
    onResetEvent(app) {
        // called when this state becomes active
        // app is the Application instance
    }

    onDestroyEvent(app) {
        // called when leaving this state
    }
}

state.set(state.PLAY, new PlayScreen());
state.change(state.PLAY);
```

## Resources

melonJS provides [resource management](resources) to load images, sounds, maps, and other assets. See the [Resources](resources) page for details.

## Tiled Integration

There is near-complete [Tiled Map Editor](https://www.mapeditor.org) integration built into melonJS. See the [tutorial](https://melonjs.org/tutorial/) and the [Tiled collision shapes](How-to-define-world-collision-shapes-in-Tiled) guide. The same `level.load(name)` call also loads [LDtk](https://ldtk.io) projects, [Sprite Fusion](https://www.spritefusion.com) maps and glTF / GLB 3D scenes ([Loading glTF / GLB scenes](3D-Loading-glTF-and-GLB-Scenes)).

## The Game Loop

When you create an `Application`, it sets up the viewport, the world container (an instance of [`World`](https://melonjs.github.io/melonJS/classes/World.html)), and the game loop.

```javascript
import { Application } from "melonjs";

const app = new Application(800, 600, {
    parent: "screen",
    scale: "auto",
});

// mandatory since 20.0 — builds the renderer and appends the canvas
// (asynchronous because the WebGPU backend acquires its device that way)
await app.init();
```

The game loop uses `requestAnimationFrame` to run at up to 60fps. Each frame executes two phases: **update** and **draw**.

### Update Phase

The update function is called on `app.world`, which is a [`Container`](https://melonjs.github.io/melonJS/classes/Container.html). The container loops through each child, calling their `update(dt)` method. If a child is another container, it recursively updates its children.

Before updating a child, the container checks:

1. If the game is paused and the object is not set to update when paused, the update is skipped.
2. The object must be in the viewport, floating, or set to `alwaysUpdate`.

The `dt` parameter is the delta time (milliseconds) since the last frame. The `update` method should return `true` if the object needs to be redrawn, or `false` to skip drawing. Only return `true` when necessary (e.g., when the object is moving or animating) — this is a key performance optimization.

### Draw Phase

Once all updates are complete, the draw cycle begins **only if** at least one update returned `true`. If all updates return `false`, drawing is skipped entirely for that frame.

For each child that needs drawing, the container calls:

1. `preDraw(renderer)` — prepares the rendering context (save state, apply transforms, tint, blend mode)
2. `draw(renderer)` — draws the renderable
3. `postDraw(renderer)` — restores the context

All draw operations in `draw()` are relative to the position and transforms applied by `preDraw()`. If you override `draw()`, draw at `(0, 0)` — the transforms handle positioning.

### Details

* [Container](Container)
* [Renderables](Renderables)
* [Rendering API](Rendering-API)
