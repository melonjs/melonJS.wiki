[WIP]

![featurecarousel_texturepacker](https://cloud.githubusercontent.com/assets/4033090/10114747/0c568f58-6429-11e5-975a-f32eedfc1505.png)

Using a texture Atlas will generally allow you to :
- save memory, by packing all your sprites into a single texture
- increase your framerate, by optimising the GPU usage
- make your game starts faster, by loading a single texture

In this tutorial we are gonna to see how to :
- use [TexturePacker](https://www.codeandweb.com/texturepacker) to create a texture atlas
- import the generated texture into a melonJS project
- add a static renderable sprite
- add a renderable animation

# create a Texture atlas

To create a new texture atlas, simply start TexturePacker and select the generic JSON (Array) framework :
![create new project](https://cloud.githubusercontent.com/assets/4033090/10099955/0678ac64-63c1-11e5-9dd8-73284057405e.png)

Then drag & drop the directory containing your sprite images to the Sprites area of TexturePacker. TexturePacker will automatically load and lay out all image files. For this example we use the assets from the texture packer example [here](https://github.com/melonjs/melonJS/tree/master/examples/texturepacker/data/img/assets) (see the cityscene folder).

![imported files](https://cloud.githubusercontent.com/assets/4033090/10100023/7a659c04-63c1-11e5-8f83-8693de9d7ee5.png)

After that use the file selection button to enter a Data file, name it `cityscene.json` and place it in the [img] folder (to follow the melonJS boilerplate structure), and do the same for the texture file by choosing `cityscene.png` in Texture file's file selector (also place it in the same folder).

Recommended settings :
- use "Power of Two" size for the texture, especially if you do plan to use the webGL renderer, to optimize the use of GPU memory
- we recommend not to use texture rotation when possible (although this will increase the final texture size), as it forces melonJS to apply a default rotation angle when drawing sprites and, based on how many sprites are to be displayed, can impact performance.

Finally press the [Publish sprite sheet] to create the sprite sheet, and we are done in TexturePacker !

# import the generated texture into a melonJS project

As this tutorial is focusing on using TexturePacker, we will assume that you are already familiar with melonJS and that you have at least a first project up & running. If you need help on starting with melonJS, we recommend you to check either our [platformer](http://melonjs.github.io/tutorial-platformer/) or [space invaders](http://melonjs.github.io/tutorial-space-invaders/) tutorial.

## Loading the texture atlas and sprite sheet in melonJS :

the first step is of course to add our two files to the list of assets to be loaded :`
````javascript
game.resources = [
    { name : "texture", type : "json", src : "data/img/cityscene.json" },
    { name : "texture", type : "image", src : "data/img/cityscene.png" }
];
````
(note that this is automatically managed by our [boilerplate](https://github.com/melonjs/boilerplate), as it builds the resources list and exposes it to your app as game.resources (build/js/resources.js) when using the grunt serve task)

Then let's create a global reference of our [Texture](http://melonjs.github.io/docs/me.CanvasRenderer.Texture.html) under the `game` namespace, so that we can reuse it later : 
````javascript
// load the texture atlas file
game.texture = new me.video.renderer.Texture(
   me.loader.getJSON("texture"),
   me.loader.getImage("texture")
);
````

# add the static background

# add the cap guy animation

# source code
https://github.com/melonjs/melonJS/tree/master/examples/texturepacker