Adding collision shape layer to your world in Tiled is pretty simple, for this you simply need to create a new object layer named "collision" and add some basic shapes to it. That's all it takes !

>Note that the object layer used for collision name MUST contain the keyword "collision" for the engine to recognize it as a collision object layer.

Once the layer has been created, select it, and just "draw" your level collision map by adding any shape using the object toolbar :

![image](https://user-images.githubusercontent.com/4033090/186040676-8b04925c-28c9-46ab-afce-10aed91c2d42.png)

In the below example, note the Rectangular shape (in dotted line) we added below the player position to define the floor area:
![Untitled](https://user-images.githubusercontent.com/4033090/186042404-47ba7cc5-ff89-4054-96fd-f4c99799d448.png)


Please note that melonJS implements collision detection using the Separating Axis Theorem algorithm. All polygons used for collision are required to be convex with all vertices defined with clockwise winding. A polygon is convex when all line segments connecting two points in the interior do not cross any edge of the polygon (which means that all angles are less than 180 degrees), as shown here below :

![image](https://user-images.githubusercontent.com/4033090/186041211-f23dba42-ce5d-41da-9a75-c171c7592452.png)


A polygon's "winding" is clockwise iff its vertices (points) are declared turning to the right (Secondary note: The image above shows COUNTERCLOCKWISE winding.)

Also if you need complex shapes to specify the parimeter of the environment, then it is recommended to use separate line segments. Lines can also be used for example when defining platform or wall elements, where you only need a specific side of the object to be collidable.