# Rendering your first pixel ◽
**To use this all graphic features you need to add the namespace `ConsoleNexusEngine.Graphics`**

Imagine the console buffer as a two-dimensional array where each pixel is one entry. So if the console has 100x50 pixels the array is [100, 50].

`Graphic` contains all methods for drawing and rendering to the console.

The safest way to make sure that the color you want to render is in the color palette is by using `NexusColorIndex.Color<1-15>`. If you try to render a color that is not in the color palette, the game will throw an exception.

```cs
// Draws the character X at position X = 0 and Y = 0 in the console buffer
Graphic.DrawPixel(new NexusCoord(0, 0), new NexusChar('X', NexusColorIndex.Color5));

// Renders the buffer and makes it actually visible
Graphic.Render();
```

Everything is first drawn into the console buffer but not shown until `Graphic.Render()` is called

# Clearing pixels from the console buffer 🗑️

```cs
// Clears the whole console buffer
Graphic.Clear();

// Clears the first row in the buffer
Graphic.ClearRow(0);

// Clears the first column in the buffer
Graphic.ClearColumn(0);

// Clears a pixel at the position X = 0 and Y = 0
Graphic.ClearPixel(new NexusCoord(0, 0));

// Remember to render the changes to the visible buffer
Graphic.Render();
```

There are more methods to clear only at a specific coordinates, etc.
Just type `Graphic.Clear` and you will get all of them listed in VS.

# Changing the background color 🎨

```cs
// To set the background color of the console you need to change the first color of the color palette
Settings.ColorPalette = new WindowsColorPalette();

// You don't need to call render here because the windows is refreshed on color palette change
//Graphic.Render();
```

# Retrieving the current buffer 1️⃣0️⃣1️⃣0️⃣

```cs
// Retrieves the whole console buffer including the pixels that are not rendered yet
NexusChar[,] buffer = Graphic.GetBuffer();

// Retrieves the pixel at position X = 0 and Y = 0
NexusChar pixel = Graphic.GetPixel(new NexusCoord(0, 0));
```

# Drawing more complex graphics 🧑‍🔬

## Drawing shapes ⭕

To draw a rectangle you can use `NexusRectangle` and for an ellipse you can use `NexusEllipse`. If you want to draw any other shape you can either draw it pixel by pixel using `Graphic.DrawPixel` or by creating your own shape by implementing the `INexusShape` interface

***

### Important
Don't create a new `NexusRectangle` or `NexusEllipse` instance every time you call `Graphic.DrawShape`<br>
Create it once on startup and cache it in a field because the performance is worse since the shape is completely redrawn every time

***

```cs
var startCoordinate = new NexusCoord(0, 0);
var character = new NexusChar(NexusSpecialChar.FullBlock, NexusColorIndex.Color5);

// Draws a filled rectangle from position X = 0 and Y = 0, 25 pixels to the right and 20 pixels down
Graphic.DrawShape(startCoordinate, new NexusRectangle(new NexusSize(25, 20), character, true));

// Draws a hollow ellipse from position X = 0 and Y = 0, 10 pixels to the right and 10 pixels down
Graphic.DrawShape(startCoordinate, new NexusEllipse(new NexusSize(10, 10), character, false));

// Remember to render the changes to the visible buffer
Graphic.Render();
```

## Drawing images 📷

***

### Important
Don't create a new `NexusImage` instance every time you call `Graphic.DrawImage`<br>
Create it once on startup and cache it in a field because the performance is worse since the image is completely reloaded every time

***

To make sure the images colors are all in the color palette you have to specify an image processor. The processor goes through every pixel in the image and replaces the original pixel with the nearest color from the color palette.
* `NexusRgbProcessor` uses RGB euclidean distance to find the nearest color.
* `NexusHspProcessor` uses the HSP color space to find the nearest color.


**To create your own processor you can implement `NexusImageProcessor`.**

```cs
var startCoordinate = new NexusCoord(0, 0);
var filepath = @"C:\path\to\image.png";

// Draws the image located at the specified file path in the original size with the RGB processor
Graphic.DrawImage(startCoordinate, new NexusImage(filepath, new NexusRgbProcessor(Settings.ColorPalette)));

// Draws the image located at the specified file path in the original size with the HSP processor
Graphic.DrawImage(startCoordinate, new NexusImage(filepath, new NexusHspProcessor(Settings.ColorPalette)));

// Draws the image located at the specified file path resized to 25% of its original size with the RGB processor
Graphic.DrawImage(startCoordinate, new NexusImage(filepath, new NexusRgbProcessor(Settings.ColorPalette), 0.25f));

// Draws the image located at the specified file path resized to 100x50 pixels with the HSP processor
Graphic.DrawImage(startCoordinate, new NexusImage(filepath, new NexusHspProcessor(Settings.ColorPalette), new NexusSize(100, 50)));

// Remember to render the changes to the visible buffer
Graphic.Render();
```

## Drawing animations from GIFs 🎞️

***

### Important
Don't create a new `NexusAnimation` instance every time you call `Graphic.DrawAnimation`<br>
Create it once on startup and cache it in a field because the current rendered frame is stored in the `NexusAnimation` itself and the performance is also worse because the animation is completely reloaded every frame

***

```cs
var startCoordinate = new NexusCoord(0, 0);
var filepath = @"C:\path\to\image.gif";

// Creates the animation located at the specified file path in the original size with the RGB processor
var animation = new NexusAnimation(filepath, new NexusRgbProcessor(Settings.ColorPalette));

// Creates the animation located at the specified file path resized to 25% of its original size with the HSP processor
animation = new NexusAnimation(filepath, new NexusHspProcessor(Settings.ColorPalette), 0.25f);

// Creates the animation located at the specified file path resized to 100x50 pixels with the RGB processor
animation = new NexusAnimation(filepath, new NexusRgbProcessor(Settings.ColorPalette), new NexusSize(100, 50));

// Draws the next frame of the animation into the console buffer
Graphic.DrawAnimation(startCoordinate, animation);

// Remember to render the changes to the visible buffer
Graphic.Render();
```