First create your physics data using the [PhysicsEditor Tool](https://www.codeandweb.com/physicseditor):

![featurecarousel_physiceditor](https://cloud.githubusercontent.com/assets/4033090/11137962/ba1421fc-89f7-11e5-95d5-5e4d2b1a0295.png)

PhysicsEditor does not currently have a specific melonJS exporter, so use the **Lime+Corona** exporter which produces standard JSON output:

```json
{
    "hotdog": [
        {
            "density": 2, "friction": 0, "bounce": 0,
            "filter": { "categoryBits": 1, "maskBits": 65535 },
            "shape": [6, 30, 11, 23, 100, 0, 104, 10, 92, 53, 57, 63, 32, 63, 8, 49]
        },
        {
            "density": 2, "friction": 0, "bounce": 0,
            "filter": { "categoryBits": 1, "maskBits": 65535 },
            "shape": [123, 24, 113, 39, 92, 53, 104, 10, 121, 15]
        }
    ]
}
```

> Note: Only the `shape` properties are used by melonJS. The `density`, `friction`, `bounce`, and `filter` values are currently ignored.

## Load the shape definition

Add the JSON file to your resources:

```javascript
{ name: "shapesdef", type: "json", src: "data/json/shapesdef.json" }
```

## Apply shapes to an Entity

Use [`body.fromJSON()`](https://melonjs.github.io/melonJS/docs/melonjs/Body.html#fromJSON) to load the shapes:

```javascript
import { Entity, Sprite, loader } from "melonjs";

class HotdogEntity extends Entity {
    constructor(x, y, settings) {
        // don't create a default shape (we load it from JSON)
        settings.shapes = [];
        super(x, y, settings);

        // add the "hotdog" shape(s) to the entity body
        this.body.fromJSON(loader.getJSON("shapesdef"), "hotdog");

        // add the hotdog sprite
        this.renderable = new Sprite(0, 0, { image: loader.getImage("hotdog") });
    }
}
```

> **Note:** PhysicsEditor automatically decomposes concave shapes into convex polygons. This may result in multiple shapes representing your original shape. melonJS handles this correctly during collision resolution, but keep it in mind if you perform manual operations on the shapes.
