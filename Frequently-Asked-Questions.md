### **1. how to optimize your game for mobile devices :**
  * Try a lower fps rate. does your game really requiring 60fps ?
  * Make sure to use a [rendering method] (http://www.melonjs.org/docs/symbols/me.sys.html#.preRender) adapted to your game.
  * For fixed (non-scrolling) level based game, try [enabling dirty rectangles] (http://www.melonjs.org/docs/symbols/me.sys.html#.dirtyRegion).
  * Enabling [double buffering] (http://www.melonjs.org/docs/symbols/me.video.html#init) could help as well to decrease the amount of draw operations.
  * Enabling and using [Object Pooling] (http://www.melonjs.org/docs/symbols/me.entityPool.html) will help reducing memory usage by reusing object and lowering the use of garbage collector
  * Try solutions like [cocoonjs] (http://ludei.com/tech/cocoonjs) or [appMobi] (www.appmobi.com) that  are providing Canvas accelerated environment on mobile devices.

### **2. how to package your game for Windows, Linux or Mac  :**
  * there are for sure several solutions out-there, but one that is known to work very well with melonJS is  [Node-Webkit] (https://github.com/rogerwang/node-webkit), a stand-alone chromium wrapper that'll let you package and distribute your games natively to Windows, Mac, and Linux.

### **3. how to access object properties or methods from another object :**
  * First step is to get a reference to the `target` object using [me.game.getEntityByName()] (http://www.melonjs.org/docs/symbols/me.game.html#getEntityByName).
  * **`me.game.getEntityByName()` should only be called once**, and the result saved to your game's global namespace.
  * For example, to get a reference to an object named "player", you should call `me.game.getEntityByName()` in your [onLevelLoaded] (http://www.melonjs.org/docs/symbols/me.game.html#onLevelLoaded) callback. If your global namespace is called `jsApp` like in the [melonJS tutorial] (http://www.melonjs.org/tutorial/index.html), save the result there:

```javascript
jsApp.player = me.game.getEntityByName("player")[0];
```

  * The return value is an array. So when you have one player object, it will be the only element in the array.
  * Now you can access properties and methods on the player object through `jsApp.player`:

```javascript
// Get current player position
var player_pos = jsApp.player.pos;

// Make player jump
jsApp.player.forceJump();
```

### **4. how to enable and use the object pooling feature :**

Object Pooling enables to greatly reduce the overhead of creating objects or entities from scratch, and is very useful with entities that are potentially repeatedly created and destroyed (like bullet or laser entities). By enabling this feature, new instances of your entity won't be created each time you need a new one (increasing memory usage and potentially slowing your game), but rather activated or pulled from the pool. When an entity is then destroyed, it is placed back into the pool to await a next request.

So, how to use this great stuff ? 
Let's have a look first on how to simply manually add an new entity (here `EntityLaser`) to the game manager :
````
// create a new laser object
var myLaser = new EntityLaser("laser", this.pos.x , this.pos.y) 
// add the laser to the game manager with z value 3
me.game.add(myLaser, 3);
// and sort everything
me.game.sort();
````

Now to use the entity pooling the first thing is to actually declared the object into the entity pool.
This action has to be done one time only, preferably in your main `loaded` function :
````
me.entityPool.add("laser", EntityLaser, true);
````
Here we both define `"laser"` as the unique identifier for `EntityLaser` entities in the entity pool, and use `true` as the last parameter `true` to actually enable the object pooling for this particular entity type.

Once this is done, After that, we are ready to create new object as before, with a slight difference on the object instantiation itself:
````
// create a new laser object
var myLaser = me.entityPool.newInstanceOf("laser", this.pos.x, this.pos.y);
// add the laser to the game manager with z value 3
me.game.add(myLaser, 3);
// and sort everything
me.game.sort();
````

As you can notice, we no longer directly instantiate the object but request a new instance of the entity identified with the `"laser"` id, which is here our `EntityLaser` entity.

One specific point of attention when using this is the object properties initialization, as you should carefully ensure that all of them are properly set/reset to their default value in the entity init method.

that's it ! 