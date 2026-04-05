## Convert Your TrueType Font

The first step is to convert your `.TTF` or `.WOFF` font into a `.PNG` (the texture) and a `.FNT` (the font definition file) for use with melonJS. Several tools are available (see the [Tools](#tools) section below), but we recommend [SnowBamboo](https://snowb.org/) — a free online converter.

<img width="1915" alt="SnowB Screenshot" src="https://user-images.githubusercontent.com/4033090/230695927-9e259bd5-3c67-4f61-9100-fdebf3201b29.png">

When configuring the converter, ensure:
* Use the original TTF font name
* Export as **BMFont TEXT (.FNT)** format
* Include the right character set (e.g., "basic" for letters and numbers)
* Use a **power-of-two** image size
* melonJS only supports **1 page** (one .PNG per .FNT file) — increase the image size rather than generating multiple pages

## Preload Your Bitmap Font

Add the font files to your resources list:

```javascript
{ name: "PressStart2P", type: "image",  src: "data/fnt/PressStart2P.png" },
{ name: "PressStart2P", type: "binary", src: "data/fnt/PressStart2P.fnt" },
```

> Note: The `.FNT` file type must be set to `binary`.

## Using Your Bitmap Font

Create a [BitmapText](https://melonjs.github.io/melonJS/docs/melonjs/BitmapText.html) instance:

```javascript
import { BitmapText } from "melonjs";

const myFont = new BitmapText(x, y, {
    font: "PressStart2P",
    text: "Hello!",
});
```

Add it to the game world:

```javascript
app.world.addChild(myFont);
```

For more details on alignment, size, and other options, see the [BitmapText documentation](https://melonjs.github.io/melonJS/docs/melonjs/BitmapText.html).

## Available Tools and Resources

### Tools

**Online**
- https://snowb.org/ (web based, free)

**macOS**
- https://71squared.com/glyphdesigner (ongoing paid license)
- https://www.bmglyph.com/ (pay once)

**Windows**
- http://www.angelcode.com/products/bmfont/

**Cross-platform**
- https://libgdx.badlogicgames.com/nightlies/runnables/runnable-hiero.jar (requires Java, free)
- https://github.com/andryblack/fontbuilder
- https://github.com/vladimirgamalyan/fontbm

### Font Resources
- https://www.fontsquirrel.com/ (100% free for commercial use, includes webfont generator)
