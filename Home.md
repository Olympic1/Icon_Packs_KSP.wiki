#### Making your own icons
**Specifications:**
* The KSP ARP Icons provided are all 32x16 png images, and are displayed in a fixed Unity label in the panel. This is the size you should aim at.
* The background color should be transparent, makes it easier to plug in if panels change etc.
* The name of the icon should be `ResourceName`.png , where `ResourceName` is the name of the resource as defined in its config files.

**Advice:**
* I highly recommend using contrast and limited colors (per image) for items this size. In my images you will see that most of them have one draw color - White, and then a resource color (which is typically contrasting to the draw color) which may have some subtle variations. by doing this it makes the two parts stand out.
* If you are drawing lines you need to make sure they are at least a full pixel wide in the final image or they will fade out in the small size.
* In this instance there will be other small icons all about each one, and best look always comes through consistency. In that case if you have to do lots of icons try and keep it "easy/simple" for yourself by not being too complex in each image.
* Always remember that what you are working on is a really small image (when its output). If you spend time on a lot of detail it will be washed out by the time it gets downsized and displayed.

**Template File:**

I created all of my icons using Inkscape so I could draw using vectors and layers and then export the flat png afterwards. But you should be able to make these with any graphic program, just remember 32x16 pixel png, and a transparent background.

Without further preamble her is the [Resource Icon Template (.svg)](ResourceTemplate.svg)

Below is a picture of what I see in Inkscape when I open this file, and the export dialog for this icon. The Background layer is simply a box of the color of the panel in the ARP, if you hide it you can see the document size instead which is that 32x16 px size. Each layer contains a shape that TriggerAu used for a bunch of icons to give you an idea of how they got layed out.

![](https://sites.google.com/site/kspalternateresourcepanel/_/rsrc/1386230661286/icons/Inkscape.PNG)
![](https://sites.google.com/site/kspalternateresourcepanel/_/rsrc/1386230766772/icons/InkscapeExport.PNG)