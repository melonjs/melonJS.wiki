## Table of Contents
1. [How to optimize your game for mobile devices](#mobile_optimization)
2. [How to package your game for Windows, Mac, or Linux](#packaging)
3. [How to access object properties or methods from another object](#property_access)
4. [How to enable and use the object pooling feature](#object_pooling)
5. [Handling mouse or touch events on multiple overlapping objects](#overlapping_touches)

***


### <a id="mobile_optimization"></a> **1. How to optimize your game for mobile devices :**
  * Try a lower fps rate. does your game really requiring 60fps ?
  * Make sure to use a [rendering method] (http://melonjs.github.io/docs/me.sys.html#preRender) adapted to your game.
  * Enabling [double buffering] (http://melonjs.github.io/docs/me.video.html#init) could help as well to decrease the amount of draw operations.
  * Enabling and using [Object Pooling] (http://melonjs.github.io/docs/me.entityPool.html) will help reducing memory usage by reusing object and lowering the use of garbage collector
  * Try solutions like [CocoonJS] (http://ludei.com/tech/cocoonjs) or [appMobi] (www.appmobi.com) that provide Canvas accelerated environments on mobile devices.
  * If you use TexturePacker [disable](http://www.codeandweb.com/texturepacker/documentation#layout) texture rotation, as it forces melonJS to apply a default rotation angle when drawing sprites and, based on how many sprites are to be displayed, can impact performances.
  * Use PNG images with alpha channel instead of the "transparent color" settings in Tiled tilesets. Even though the performance burden will occur only on load, you will notice it frequently if the map is loaded more than once while playing.

***


### <a id="packaging"></a> **2. How to package your game for Windows, Mac, or Linux :**
  * There are several solutions out-there, but one that is known to work very well with melonJS is [Node-Webkit] (https://github.com/rogerwang/node-webkit), a stand-alone chromium wrapper that will let you package and distribute your games natively for Windows, Mac, and Linux.

***


### <a id="property_access"></a> **3. How to access object properties or methods from another object :**
  * First step is to get a reference to the *target* object using [me.game.getEntityByName()] (http://melonjs.github.io/docs/me.game.html#getEntityByName).
  * **`me.game.getEntityByName()` should only be called once**, and the result saved to your game's global namespace.
  * For example, to get a reference to an object named "player", you should call `me.game.getEntityByName()` in your [onLevelLoaded] (http://melonjs.github.io/docs/me.game.html#onLevelLoaded) callback. If your global namespace is called `game` like in the [melonJS boilerplate] (https://github.com/melonjs/boilerplate), save the result there:

```javascript
game.player = me.game.getEntityByName("player")[0];
```

  * The return value is an array. So when you have one player object, it will be the only element in the array.
  * Now you can access properties and methods on the "player" object through `game.player`:

```javascript
// Get current player position
var player_pos = game.player.pos;

// call one of the player function
game.player.foo();
```

***


### <a id="object_pooling"></a> **4. How to enable and use the object pooling feature :**

Object Pooling allows you to greatly reduce the overhead of creating entities programmatically, and it is very useful with entities that are created and destroyed often (like bullet or laser entities). By using this feature, new instances of your entity won't be created each time you need a new one (which increases memory usage and potentially slowing your game), but rather activated or pulled from the pool. When an entity is then destroyed, it is placed back into the pool to await the next request.

So, how to use this great stuff? Let's have a look first at how to manually add an new entity (here `EntityLaser`) to the game manager:

```javascript
// Create a new laser object
var myLaser = new EntityLaser("laser", this.pos.x , this.pos.y);
// Add the laser to the game manager with z value 3
me.game.add(myLaser, 3);
// And sort everything
me.game.sort();
```

Now to use entity pooling, the first thing is to associate a unique identifier to the object's class within the entity pool. This action has to be done one time only, preferably in your main `loaded` function:

```javascript
me.entityPool.add("laser", EntityLaser, true);
```

Here we define `"laser"` as the unique identifier for the `EntityLaser` class in the entity pool. Also note that `true` is used as the last parameter to actually enable the object pooling for this particular entity type.

After this is done, we are ready to create new entities as before, with a slight difference on the object instantiation itself:

```javascript
// Create a new laser object
var myLaser = me.entityPool.newInstanceOf("laser", this.pos.x, this.pos.y);
// Add the laser to the game manager with z value 3
me.game.add(myLaser, 3);
// And sort everything
me.game.sort();
```

As you can notice, we no longer directly instantiate the object but request a new instance of the entity identified by the `"laser"` id, which was declared to use our `EntityLaser` class.

One specific point of attention when using this is the object properties initialization, as you should carefully ensure that all of them are properly set/reset to their default value in the entity init method.

That's it!

***


### <a id="overlapping_touches"></a> **5. Handling mouse or touch events on multiple overlapping objects :**

For most uses, the mouse/touch listeners will work great as long as the rects are in different parts of the screen. If any of them overlap you can run into trouble quickly. One obvious example is when registering mouse/touch events for the same `me.Rect` on multiple objects; wanting to use `me.game.viewport` is rather common.

The trouble starts when you want to release the event, because a callback isn't provided to `me.input.releasePointerEvent()` specifying which callback should be released. Instead, it releases all callbacks on the provided `me.Rect`. (Side note: This may change in a future version of melonJS.)

As an immediate workaround, consider changing your code to register the event in a single "top level" object, and then delegate the event using the super awesome minpubsub!

First, the top-level event handler should be updated to only re-publish the event:
```javascript
me.input.registerPointerEvent("mousedown", me.game.viewport, function (event) {
    me.event.publish("mousedown", [ event ]);
});
```

Then setup some event listeners:

```javascript
this.mouseDown = me.event.subscribe("mousedown", function (event) {
    console.log(event.pointerId, event.gameX, event.gameY); // etc ...
});
```

When you are ready to destroy the object which has an open subscription, you must unsubscribe:

```javascript
me.event.unsubscribe(this.mouseDown);
```

And you can safely destroy the event delegator when you no longer need to handle any mouse/touch events:

```javascript
me.input.releasePointerEvent("mousedown", me.game.viewport);
```

***