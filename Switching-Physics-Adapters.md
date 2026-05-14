# Switching Physics Adapters

melonJS 19.5+ has a swappable physics layer. The built-in SAT physics is the default; alternative engines (`@melonjs/matter-adapter`, future Box2D adapter, custom adapters) plug in via the same `PhysicsAdapter` interface.

This page covers what stays the same, what changes by design, and the porting pitfalls to watch for.

## Picking an adapter

```ts
import { Application, BuiltinAdapter, video } from "melonjs";
import { MatterAdapter } from "@melonjs/matter-adapter";

new Application(800, 600, {
    parent: "screen",
    renderer: video.AUTO,
    physic: new BuiltinAdapter(),          // default; same as omitting `physic`
    // physic: new MatterAdapter({ gravity: { x: 0, y: 5 } }),
});
```

`Application` accepts either an adapter instance or one of the built-in `physic: "builtin"` / `"matter"` shortcuts.

## What stays the same

The `PhysicsAdapter` interface is the portable surface. Code written against these works on every adapter:

- `bodyDef` (declarative body description on the renderable)
- `addBody` / `removeBody` (auto-called by `Container.addChild` / `removeChild`)
- `getVelocity` / `setVelocity` — read & write velocity
- `applyForce` / `applyImpulse` — Newtonian force / impulse application
- `setPosition` / `setStatic` / `setGravityScale` / `setFrictionAir` / `setMaxVelocity`
- `setCollisionType` / `setCollisionMask`
- `setSensor` — solid ⇄ pass-through toggle
- `isGrounded` — currently in contact with a body below me
- The four collision hooks on `Renderable`: `onCollision`, `onCollisionStart`, `onCollisionActive`, `onCollisionEnd`
- The `CollisionResponse` object passed to those hooks (`overlapV.y > 0` = A above B, regardless of underlying engine)

If your gameplay code only touches the list above, it's portable across adapters.

## Optional / capability-gated APIs

These are typed as optional on the `PhysicsAdapter` interface. Check `adapter.capabilities.<feature>` or `typeof adapter.<method> === "function"` before calling:

| Method | Available on |
|---|---|
| `setAngle(r, angle)` | matter (built-in is a no-op stub; SAT bodies don't rotate) |
| `raycast(from, to)` | matter (built-in exposes equivalent via `collision.rayCast` top-level util) |
| `queryAABB(rect)` | matter |
| `getMaxVelocity(r)` | both |

## Behavioural differences (by design)

These differences are **expected** and stem from each engine's design — they're documented here so you can plan around them, not because either one is wrong.

| Behaviour | Builtin (SAT) | Matter |
|---|---|---|
| `applyForce` units | `force.x` is added directly to `vel.x` each frame (units = px/frame²) | `force / mass * dt²` per step (Newtonian; small forces) |
| `setVelocity` for an impulse | Immediate `vel` assignment | `Matter.Body.setVelocity` — also resets `positionPrev` to keep Verlet coherent |
| Walking up a 45° slope | Force-per-frame; even small `WALK_FORCE` climbs | Newtonian; needs `walk_force > mass * g * sin θ` to overcome gravity-along-slope |
| `onCollision` returning `false` to opt out of solid response | ✅ honored | ❌ ignored — matter's solver has already resolved separation by the time the hook fires; use `setSensor` instead |
| Body rotation under torque | ❌ ignored (SAT bodies don't rotate) | ✅ unless `fixedRotation: true` (the matter-adapter default to match SAT) |
| One-way platforms | `return false` from `onCollision` (SAT skips the response) | `setSensor(platform, true)` + manual landing snap in `onCollisionActive` |
| Slope handling | Custom slope-hack pattern (`response.overlapV.y = abs(overlap)` to force upward push) | Geometric — slopes must be authored as proper ramps with no approach wall; alternatively snap-to-surface in `onCollisionActive` |
| Continuous collision detection | ❌ — fast objects can tunnel | ✅ matter has it |
| Sleeping bodies | ❌ | ✅ |
| Constraints (springs, joints) | ❌ | ✅ via raw `Matter.Constraint` (reach the engine via `adapter.engine`) |

## Porting pitfalls

### `isGrounded` is **literal**, not predictive

It returns `true` whenever there's at least one active contact with a body whose center is below this one's. Inside an `onCollisionStart` handler for a stomp, the enemy you just landed on already counts as "ground" — so `!isGrounded` is **not** a reliable proxy for "I was airborne before this contact started."

Use the body's pre-contact **velocity** instead (`vel.y > 0` = I was falling at the moment of contact).

### Matter forces are *much* smaller than builtin forces

If you tuned `WALK_FORCE = 0.4` on the builtin adapter and switch to matter, the player will rocket sideways across the screen because `force/mass * dt²` with `dt ≈ 16` and a typical 64×96 sprite (`mass ≈ 6`) gives a velocity contribution of ~`30` per step. Most matter platformers use forces in the `0.01–0.05` range. Start two orders of magnitude smaller and tune up.

### `applyForce` on matter is not a "one-shot impulse"

It's a sustained Newtonian force. matter resets `body.force` to zero at the end of each step, so the force only acts for one step — but that one step's contribution is `force / mass * dt²`, which depends on `dt` and the body's mass. For an instant velocity change (a jump, a dash, a knockback), use `setVelocity` or `applyImpulse`, not `applyForce`.

### `body.position` is the centroid in matter; `renderable.pos` is top-left in melonJS

If your code reads `body.position` directly to put a UI marker over the body, the marker is offset by half the sprite's size. Either read `renderable.pos` (which the adapter keeps in sync), or compute `body.position - posOffset` where `posOffset` is half the sprite's extents.

### Polyline bodies (zero-thickness lines) don't translate to matter

matter can't build a body from collinear vertices. The TMX object factory still creates a `Line` shape for `<polyline>` objects, but the matter adapter falls back to an axis-aligned bounding box (also zero-area, so effectively unusable). Replace polyline bodies with thin rectangles when using matter — or post-process at load time and call `adapter.updateShape(child, [new Rect(0, 0, w, thickness)])`.

### `response.overlapV` has a sign convention you might not expect

Matches legacy melonJS SAT: `overlapV.y > 0` means body `a` is **above** body `b` in canvas coordinates. matter's native `pair.collision.normal` is the opposite sign — the adapter negates it for you when synthesizing `response`, so portable handlers never see the sign flip.

### Collision filter / mask: both names work in both adapters

```ts
// All four assignments are equivalent — use whichever matches your background:
body.collisionType = collision.types.PLAYER_OBJECT;          // melonJS legacy
body.collisionFilter.category = collision.types.PLAYER_OBJECT; // matter-native

body.collisionMask = collision.types.ENEMY_OBJECT;
body.collisionFilter.mask = collision.types.ENEMY_OBJECT;
```

In `@melonjs/matter-adapter`, these are live getters/setters over the same underlying state — they can't drift.

## Recommended porting checklist

1. **Boot banner** — verify your adapter's `physic: <name>` line appears in the console.
2. **Gravity** — start with `gravity: { x: 0, y: 4 }` (matter-native default × ~4) for arcade-feel platformers; tune from there.
3. **Forces** — divide your existing builtin `applyForce` magnitudes by ~30–100 as a starting point.
4. **`fixedRotation`** — pass `fixedRotation: true` in any `bodyDef` that should stay axis-aligned (the matter adapter defaults this to `true` to match SAT, but it's explicit-is-better).
5. **One-way platforms / slopes** — replace SAT-response hacks with `setSensor` + manual snap-to-surface in `onCollisionActive`.
6. **Stomp / "was I airborne" checks** — replace `!isGrounded` with `vel.y > 0` reads (the pre-contact velocity).
7. **TMX polylines** — give them thickness at load time.
8. **Test** — collision events fire as expected, no false hurts on stomp, no stuck-on-slope behaviour.

If you hit something that surprises you and isn't on this list, [open an issue](https://github.com/melonjs/melonJS/issues) — it probably belongs here.
