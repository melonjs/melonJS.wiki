[SpriteIlluminator](https://www.codeandweb.com/spriteilluminator) generates **normal maps** for 2D sprites, encoding surface direction per pixel as RGB. Combined with melonJS's lit sprite pipeline (added in 19.3.0), this gives you per-pixel dynamic lighting on flat sprites — characters, props, and tiles can react to a moving `Light2d` with realistic highlights and shadows, without baking lighting into the artwork.

This page walks through the full workflow:

- Generate normal maps with SpriteIlluminator
- Pack color + normal sheets together with TexturePacker (`Pack with same layout`)
- Wire them into a `TextureAtlas` and / or `Sprite` in melonJS
- Add a `Light2d` to drive the lighting

> Per-pixel normal-map lighting requires a **GPU backend** — WebGL 2 or WebGPU, both of which implement the lit pipeline. The Canvas renderer ignores `normalMap` and emits a one-shot console warning if any active light is uploaded; flat sprites still render correctly, and `Light2d` glow and stage ambient lighting still draw there.

# Step 1 — Generate normal maps

Open SpriteIlluminator and drag your sprite images (or a folder containing them) onto the SpriteIlluminator window.

Select all imported sprites, then apply the **Bevel** and **Emboss** effects from the right-hand panel — these give the sprites the appearance of depth that the lighting will then highlight.

Publish the normal maps to the same directory as your sprites. The default settings save each as `<spritename>_n.png` (the trailing `_n` suffix is the convention used by SpriteIlluminator and TexturePacker's "Pack with same layout" option).

# Step 2 — Pack with TexturePacker

Open TexturePacker and create a new sprite sheet project. Drag the directory containing **both** your color sprites and the `*_n.png` normal maps onto the TexturePacker window.

In the **Normal Maps** section of the right-hand panel, enable **`Pack with same layout`**. This makes TexturePacker generate two output sheets — your color atlas and a matching normal-map atlas — using identical UV layouts so a single set of region coordinates works for both.

Set the data file format to **JSON (Array)** (this is what melonJS's `TextureAtlas` parses) and publish the sprite sheet. You'll get four files:

- `spritesheet.json` — atlas region data
- `spritesheet.png` — color atlas
- `spritesheet_n.png` — paired normal-map atlas (same layout)

# Step 3 — Load the assets in melonJS

Add the three files to your resource list:

```javascript
const resources = [
    { name: "scene", type: "json", src: "data/img/spritesheet.json" },
    { name: "scene", type: "image", src: "data/img/spritesheet.png" },
    { name: "scene_n", type: "image", src: "data/img/spritesheet_n.png" },
];
```

# Step 4 — Build a paired TextureAtlas

Construct the atlas with the optional `normalMap` option — this pairs the normal-map image with the color image at the same UVs:

```javascript
import { TextureAtlas, loader } from "melonjs";

const atlas = new TextureAtlas(
    loader.getJSON("scene"),
    loader.getImage("scene"),
    { normalMap: loader.getImage("scene_n") },
);
```

Sprites built from this atlas automatically inherit the paired normal map. They'll be routed through the GPU renderer's lit pipeline (WebGL 2 or WebGPU) whenever an active `Light2d` is in the scene:

```javascript
import { Sprite } from "melonjs";

// single static sprite from the atlas
const player = new Sprite(x, y, {
    image: atlas,
    region: "player.png",
});

// or an animated sprite — use `getAnimationSettings()` to populate the
// atlas + atlasIndices fields the constructor needs for `addAnimation()`
const animFrames = ["walk_01.png", "walk_02.png", "walk_03.png"];
const character = new Sprite(x, y, {
    ...atlas.getAnimationSettings(animFrames),
});
character.addAnimation("walk", animFrames, 1000 / 8);
character.setCurrentAnimation("walk");
```

## Sidecar pattern (no atlas)

If you don't need an atlas — e.g. a single full-screen tile or a one-off prop — pass the normal map directly via `settings.normalMap`:

```javascript
const wall = new Sprite(x, y, {
    image: loader.getImage("wall"),
    normalMap: loader.getImage("wall_n"),
});
```

# Step 5 — Add a Light2d

`Light2d` is a first-class world Renderable. Add it to your container like any other sprite — its position drives the per-pixel lighting math on every normal-mapped sprite in the scene:

```javascript
import { Light2d, game } from "melonjs";

const cursor = new Light2d(
    game.viewport.width / 2,
    game.viewport.height / 2,
    400,                  // radiusX
    400,                  // radiusY
    "#ffffff",            // color
    1.5,                  // intensity
);

// SpriteIlluminator-style: invisible logical light source — the lighting
// effect on normal-mapped sprites is what's visible, not a glowing spot
cursor.illuminationOnly = true;

game.world.addChild(cursor);
```

To follow the cursor, register a pointer event:

```javascript
import { input } from "melonjs";

input.registerPointerEvent("pointermove", game.viewport, (event) => {
    cursor.centerOn(event.gameX, event.gameY);
});
```

# Step 6 — Set an ambient floor

By default, areas of normal-mapped sprites that face away from any light render pure black. Set an ambient color on your stage so the unlit hemisphere remains visible:

```javascript
class PlayScreen extends Stage {
    onResetEvent() {
        // mid-gray floor — matches the cocos2d / SpriteIlluminator default
        this.ambientLightingColor.setColor(127, 127, 127);

        // ... rest of scene setup ...
    }
}
```

> `ambientLightingColor` is independent from `ambientLight` — the latter is the dark overlay that `Light2d` cutouts punch through (a different lighting feature for non-normal-mapped scenes).

# Tuning the look

Each `Light2d` exposes properties you can adjust per-light:

| Property              | Default                              | Effect |
|-----------------------|--------------------------------------|--------|
| `intensity`           | 0.7                                  | Brightness multiplier on the light's color |
| `color`               | white                                | Tints the lighting contribution |
| `radiusX`, `radiusY`  | constructor                          | Visible reach of the light (quadratic falloff to 0 at the radius) |
| `lightHeight`         | `max(radiusX, radiusY) * 0.075`      | Z-axis component of the light direction. Low = grazing across the surface (dramatic relief); high = head-on (more uniform brightness on the lit hemisphere) |
| `illuminationOnly`    | `false`                              | When `true`, the light's own gradient texture isn't drawn — only its effect on normal-mapped surfaces is visible |

The lit pipeline supports up to **8 concurrent active lights** per stage. Sprites without a normal map render through a uniform-branch fast path with zero per-pixel cost.

# Live example

The repository ships a `SpriteIlluminator` example demonstrating the full workflow with assets ported from CodeAndWeb's [cocos2d-x dynamic-lighting demo](https://github.com/CodeAndWeb/cocos2d-x-dynamic-lighting-example):

- Background tile (no normal map → unlit fast path)
- Foreground prop tile via raw image + sidecar `settings.normalMap`
- Animated 8-frame character via `TextureAtlas({ normalMap })`
- Visible `lightbulb.png` sprite + invisible `Light2d` that follows the cursor
- Mid-gray ambient floor

See [`packages/examples/src/examples/spriteIlluminator/`](https://github.com/melonjs/melonJS/tree/master/packages/examples/src/examples/spriteIlluminator) and the [live demo](https://melonjs.github.io/melonJS/examples/sprite-illuminator/).

# Related

- [How to use Texture Atlas with TexturePacker](How-to-use-Texture-Atlas-with-TexturePacker)
- [SpriteIlluminator documentation](https://www.codeandweb.com/spriteilluminator/documentation)
- [SpriteIlluminator + TexturePacker tutorial](https://www.codeandweb.com/spriteilluminator/tutorials/lighting-demo-cocos2d-x) (cocos2d-x version of this workflow)
