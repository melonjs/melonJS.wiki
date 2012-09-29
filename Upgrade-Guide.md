This page list the APIs change between melonJS release, and will provide you guideline to easily upgrade :

# 0.9.4 to 0.9.5

# 0.9.3 to 0.9.4
* no API change

# 0.9.2 to 0.9.3
* no API change

# 0.9.1 to 0.9.2
* **Player Movement :**<br>
In the previous version of melonJS, the `updateMovement()` function was returning a Boolean, indicating if the player velocity changed (final velocity different from 0) :

`// check & update player movement`<br>
`var updated = this.updateMovement();`<br>
`// update animation if updated`<br>
`if (updated)`<br>
`{`<br>
`   // update objet animation`<br>
`  this.parent(this);`<br>
`   return true;`<br>
`}`<br>
`return false;`<br>

In the 0.9.2 version of melonJS, the `updateMovement()` function now returns a collision “vector”, giving you indication on how you collided with the environment (the level itself, not other entities). Assuming that you don’t need that information, if you just want to upgrade you existing game, the simple solution is to do the following :

`// check & update player movement`<br>
`this.updateMovement();`<br>
`// update animation if updated`<br>
`if (this.vel.x!=0 || this.vel.y!=0)`<br>
`{`<br>
`   // update objet animation`<br>
`   this.parent(this);`<br>
`   return true;`<br>
`}`<br>
`return false;`<br>

As you can see, we replaced the `updated` variable by a check on `(this.vel.x!=0 || this.vel.y!=0)`, and since this what was returned by the `updateMovement()` in the previous version, it gives us exactly the same behavior.

* **fadeIn/fadeout effect :**<br>

in melonJS 0.9.2, the fade effect are now taking as input a duration in ms, where it was in framecount for the previous version :

before :<br>
`// set a fade transition effect`<br>
`me.state.transition("fade","#000000", 30); // 30 frame`

now :<br>
`// set a fade transition effect`<br>
`me.state.transition("fade","#000000", 500); // 500ms`

# 0.9.0 to 0.9.1
* no API change