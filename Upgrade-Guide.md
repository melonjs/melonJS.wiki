This page list the APIs change between melonJS release, and will provide you guideline to easily upgrade :

# 0.9.6 to 0.9.7 (development version)
* default alignment for [`me.BitmapFont`](http://www.melonjs.org/docs/symbols/me.BitmapFont.html) has been changed to 'left', in order to be inline with [`me.Font`](http://www.melonjs.org/docs/symbols/me.Font.html) and the corresponding default CSS text align property.

* new `me.Font.textBaseline` and default set to 'top', to match default behavior of `me.BitmapFont`. Y-coordinate now points to the top of the text by default, instead of the alphabetic baseline (as in CSS default).

* the `me.BitmapFont.measureText` function now takes `context` as first parameter, as for the `me.Font.measureText` function

* [`me.ObjectEntity`](http://www.melonjs.org/docs/symbols/me.ObjectEntity.html) does not inherit anymore from [`me.AnimationSheet`](http://www.melonjs.org/docs/symbols/me.AnimationSheet.html); [`me.SpriteObject`](http://www.melonjs.org/docs/symbols/me.SpriteObject.html) or [`me.AnimationSheet`](http://www.melonjs.org/docs/symbols/me.AnimationSheet.html) can now be set through the new `renderable` property.

* [`me.Renderable`](http://www.melonjs.org/docs/symbols/me.Renderable.html) objects position are now set based on the corresponding [`me.ObjectEntity`](http://www.melonjs.org/docs/symbols/me.ObjectEntity.html) container anchor point. With default position being (around) the center of the [`me.ObjectEntity`](http://www.melonjs.org/docs/symbols/me.ObjectEntity.html). To change the default anchor point value you can for example use the following to align the [`me.Renderable`](http://www.melonjs.org/docs/symbols/me.Renderable.html) object to the center-bottom line of the entity : `me.ObjectEntity.anchorPoint.set(0.5, 1.0);`

* `me.InvisibleEntity` has been removed, as following previous changes, this can now be achieved using a [`me.ObjectEntity`](http://www.melonjs.org/docs/symbols/me.ObjectEntity.html) without a renderable component.

* [`me.TMXTileMap`](http://www.melonjs.org/docs/symbols/me.TMXTileMap.html), [`me.TMXLayer`](http://www.melonjs.org/docs/symbols/me.TMXLayer.html) and friends now inherit from [`me.Renderable`](http://www.melonjs.org/docs/symbols/me.Renderable.html). The `width` and `height` properties now measure the layer size in pixels (replaces the old `realwidth` and `realheight` properties). And the `cols` and `rows` properties now measure layer size in tiles (replaces the old `width` and `height` properties).

* `me.ImageLayer.offset` is now `me.ImageLayer.pos`

* [`me.Viewport.shake()`](http://www.melonjs.org/docs/symbols/me.Viewport.html#shake) accepts `duration` parameter in *milliseconds* instead of frames.

* HTML5 Audio is now no longer disabled on mobile devices. The reason for it, is first to allow audio support when using mobile accelerated framework like cocoonJS, but as well because of the improved audio support in iOS6, for which we have a first beta implementation. if you however still wish to disable audio on mobile for your device (to make sure it will work anyway), you can use something like the following piece of code (which is the one we actually removed from melonJS) to disable audio on mobile devices, except for cocoonJS. 

```javascript
// check for specific platform
if ((me.sys.ua.search("iphone") > -1) || (me.sys.ua.search("ipod") > -1) || 
     (me.sys.ua.search("ipad") > -1) || (me.sys.ua.search("android") > -1)) {
        // if on mobile device, without a specific HTML5 acceleration framework
	if (!navigator.isCocoonJS) {
		// disable sound for now
		me.sys.sound = false;
       }
}
```

# 0.9.5 to 0.9.6
* no API change

# 0.9.4 to 0.9.5
* [`me.GUI_Object`] (http://www.melonjs.org/docs/symbols/me.GUI_Object.html) :<br>
the `onClicked()` function has been renamed to `onClick()`

* [`me.sys.scale`] (http://www.melonjs.org/docs/symbols/me.sys.html#.scale) :<br>
is now a [`me.Vector2d`](http://www.melonjs.org/docs/symbols/me.Vector2d.html) object, allowing the engine to use different scaling factor on both X and Y axis`.

* floating object :<br>
Floating objects drawing position is now automatically managed by the engine. Which means that were previously you had to manually take care of positioning your object using screen coordinates (by subtracting the viewport position), the position vector will now be directly interpreted as screen or world coordinates, based on the object floating property.

* `me.video.getScreenCanvas()` and `me.video.getScreenFrameBuffer`:<br>
following the recent added scaling features, functions to get a reference to the system canvas and corresponding context have been renamed to [`me.video.getSystemCanvas()`](http://www.melonjs.org/docs/symbols/me.video.html#getSystemCanvas) and [`me.video.getSystemContext()`](http://www.melonjs.org/docs/symbols/me.video.html#getSystemContext).

* `me.ObjectEntity.checkCollision()` has been replaced by [`me.ObjectEntity.collide(Boolean)`](http://www.melonjs.org/docs/symbols/me.ObjectEntity.html#collide)<br>
the function also takes an optional parameter to specify if melonJS should check for multiple collision.

* the [`me.ObjectEntity.visible`](http://www.melonjs.org/docs/symbols/me.SpriteObject.html#visible) property is now used to control if the object has to be drawn (end-user visibility flag). If you need to check if the object is currently visible in the viewport, please use the [`inViewport`](http://www.melonjs.org/docs/symbols/me.SpriteObject.html#inViewport) property.

* Parallax Layers :<br> 
The previous (hackish) parallax layer implementation has been rewritten using the new Image Layer feature available in Tiled 0.9.0.

# 0.9.3 to 0.9.4

* Map rendering : melonJS added a dynamic layer rendering feature (configurable [globally] (http://www.melonjs.org/docs/symbols/me.sys.html#.preRender) or per layer through Tiled by adding the `preRender` property in your layer property list). Layers are now using the dynamic renderer by default (while previous version of melonJS was using off-screen rendering)

# 0.9.2 to 0.9.3
* no API change

# 0.9.1 to 0.9.2
* **[`ObjectEntity.updateMovement()` function](http://www.melonjs.org/docs/symbols/me.ObjectEntity.html#updateMovement) :**<br>
In the previous version of melonJS, the `updateMovement()` function was returning a Boolean, indicating if the player velocity changed (final velocity different from 0) :

```javascript
// check & update player movement
var updated = this.updateMovement();
// update animation if updated
if (updated)
{
    // update objet animation
    this.parent(this);
    return true;
}
return false;
```

In the 0.9.2 version of melonJS, the `updateMovement()` function now returns a collision “vector”, giving you indication on how you collided with the environment (the level itself, not other entities). Assuming that you don’t need that information, if you just want to upgrade you existing game, the simple solution is to do the following :

```javascript
// check & update player movement
this.updateMovement();
// update animation if updated
if (this.vel.x!=0 || this.vel.y!=0)
{
    // update objet animation
    this.parent(this);
    return true;
}
return false;
```

As you can see, we replaced the `updated` variable by a check on `(this.vel.x!=0 || this.vel.y!=0)`, and since this what was returned by the `updateMovement()` in the previous version, it gives us exactly the same behavior.

* **[`me.state.transition()` fadeIn/fadeout functions] (http://www.melonjs.org/docs/symbols/me.state.html#transition) :**<br>

in melonJS 0.9.2, the fade effect are now taking as input a duration in ms, where it was in framecount for the previous version :

before :<br>
```javascript
// set a fade transition effect
me.state.transition("fade","#000000", 30); // 30 frame
```

now :<br>
```javascript
// set a fade transition effect
me.state.transition("fade","#000000", 500); // 500ms
```

# 0.9.0 to 0.9.1
* no API change