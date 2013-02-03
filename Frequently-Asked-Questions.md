### **1. how to optimize your game for mobile devices :**
  * Try a lower fps rate. does your game really requiring 60fps ?
  * Make sure to use a [rendering method] (http://www.melonjs.org/docs/symbols/me.sys.html#.preRender) adapted to your game.
  * For fixed (non-scrolling) level based game, try [enabling dirty rectangles] (http://www.melonjs.org/docs/symbols/me.sys.html#.dirtyRegion).
  * Enabling [double buffering] (http://www.melonjs.org/docs/symbols/me.video.html#init) could help as well to decrease the amount of draw operations.
  * Try solutions like [appMobi] (www.appmobi.com) or [cocoonjs] (http://ludei.com/tech/cocoonjs) that  are providing Canvas accelerated environment on mobile devices.

### **2. how to access object properties or methods from another object :**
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

### **3. how to prevent the webview from moving on a swipe  :**
 * Simply add the following code to your project (note that this require to register on the window document itself and not the canvas)
```javascript
if (me.sys.touch) {
   /* This code prevents the webview from moving on a swipe */
   preventDefaultScroll = function(e) {
      e.preventDefault();
      window.scroll(0,0);
      return false;
   };
   window.document.addEventListener('touchmove', preventDefaultScroll, false);
}
```