since version 1.0.0, melonJS introduced the concept of Collision shape, that replaced the old `collisionBox` implementation by a more generic and flexible API.

A collision shape is either a `me.Rect`, `me.Ellipse` or `me.PolyShape` object attached to the object entity, and (when using Tiled), a collision Shape is automatically added to your entity based on the object size and shape defined in Tiled.

Collision shape can also be manually managed through the following functions :
- `addShape()` to add a new shape to your objects
- `setShape()` to set the default shape to be used for collision
- `getShape()` to get the current collision shape (also used internally by the engine)

Shape object are now also relative to their parent object (here an entity), which means that by default their position vector is `(0, 0)`

Additionally Shape objects also define a `getBounds` function that can be used to get the corresponding bounding box (rectangle) of that Shape, that is useful most of all when managing non rectangular shape (melonJS uses this internally to define to calculate the collision using AABB for now, generate the quadtree in the ticket-103 branch, or identify which objects has been clicked).

Usage example :
---------------