Adding a collision shape layer to your world in Tiled is straightforward — create a new object layer named "collision" and add shapes to it.

> Note: The object layer name **must** contain the keyword "collision" for the engine to recognize it as a collision layer.

Once the layer is created, select it and draw your collision shapes using the object toolbar:

![image](https://user-images.githubusercontent.com/4033090/186040676-8b04925c-28c9-46ab-afce-10aed91c2d42.png)

In the example below, the rectangular shape (dotted line) below the player defines the floor area:

![Untitled](https://user-images.githubusercontent.com/4033090/186042404-47ba7cc5-ff89-4054-96fd-f4c99799d448.png)

## Supported Shapes

You can use any of Tiled's shape tools:

- **Rectangle** — the most common, ideal for floors, walls, and platforms
- **Ellipse** — for curved collision areas
- **Polygon** — for custom shapes (convex or concave)
- **Polyline** — for one-sided surfaces like platforms or slopes

## Convex and Concave Polygons

melonJS uses the Separating Axis Theorem (SAT) for collision detection. While SAT requires convex polygons, **melonJS automatically decomposes concave polygons into convex triangles** — so you can freely draw any polygon shape in Tiled without worrying about convexity.

![image](https://user-images.githubusercontent.com/4033090/186041211-f23dba42-ce5d-41da-9a75-c171c7592452.png)

> **Tip:** For best results, keep polygons as simple as possible. Complex concave shapes with many vertices will be decomposed into more triangles, which can increase collision checks.

## Lines and Platforms

Line segments (polylines) are useful for:
- **Platforms** — one-sided collision where the player can jump through from below
- **Slopes** — angled surfaces for smooth terrain
- **Walls** — edges where only one side should be collidable

Use separate line segments in Tiled to define these elements rather than closed polygons.

## Collision Properties

You can set custom properties on collision objects in Tiled that melonJS will pick up:

- **type** — set to `"platform"` for pass-through platforms, or `"slope"` for slopes
- **class** — assign a class name to match registered object factories

See the [platformer tutorial](https://melonjs.org/tutorial/) for examples of how platforms and slopes are handled in the player's `onCollision` callback.
