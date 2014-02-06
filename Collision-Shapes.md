**[DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT]**

* collisionBox was a rect within the rect object and was kind of an ugly hack-ish implementation (with the colPos stuff, etc...)
* collisionBox has been replaced by a more generic "shape" object that is (are) accessible by using the getShape() function, that will return the current active collision Shape (although only one is managed now)
* a Shape can be either a Rectangle object (me.Rect), and Ellipse (me.Ellipse) or a Polygon (me.PolyShape), and are based on the initial object shape defined in Tiled (now they all can be used!)
* Shape object are now relative to their parent object (here entity), which means that by default their pos vector equals 0
* the getBounds function can be used to get the corresponding bounding box (rectangle) for the current Shape, that is useful most of all when managing non rectangular shape (melonJS uses this internally to define to calculate the collision using AABB for now,  generate the quadtree in the ticket-103 branch, or identify which objects has been clicked)
* Entity Object have a "shortcut" getBounds function that will returns the bounding box of the active entity collision shape
* getBounds will return each time a new object, but also takes an optional me.Rect object as parameter that will then be used to return the bounds rect (this is useful to avoid creating an object each time you call getBounds):