### **1. how to optimize your game for mobile devices :**
  * Try a lower fps rate. does your game really requiring 60fps ?
  * Make sure to use a rendering method adapted to your game.
    http://www.melonjs.org/docs/symbols/me.sys.html#.preRender
  * Fox fixed (non-scrolling) level based game, try enabling dirty rectangles :
    http://www.melonjs.org/docs/symbols/me.sys.html#.dirtyRegion 
  * Enable double buffering could help as well in decreasing the amount of draw operations.
    http://www.melonjs.org/docs/symbols/me.video.html#init
  * Try solution like [appMobi] (www.appmobi.com) or [cocconjs] (http://ludei.com/tech/cocoonjs) that provided Canvas accelerated environment on mobile devices