# Overview
Dynamic Draw is a plugin that can be installed alongside Paint.Net that enables much more in-depth illustration as well as tablet drawing. It's useful for making effects like hearts or rain, textures, and repetitive textures like grass.

## Install Location
After putting the DynamicDraw folder within the Effects folder of your Paint.NET installation, you will see it appear under the Effects → Tools menu.  

![Plugin Install Location](https://i.imgur.com/xJUovIl.png)

## Using the Plugin
The white rectangle is your image, also called the canvas. The rectangle centered around the mouse is the brush indicator, which hints at the bounds of the brush. On the right side of the screen are the settings, which are separated into collapsible sections.  

![Plugin Layout](https://i.imgur.com/BsDlD7n.png)

## Canvas Behavior
### Navigation
Use the Canvas Zoom slider under the Basics section, or Ctrl + Mouse Wheel to zoom in and out.  
Use the Canvas Angle slider under the Basics section, or Shift + Mouse Wheel to rotate the canvas. This is useful mainly for tablet users.  

When zoomed in, you can move the image by panning. Use the middle mouse button or Ctrl + left mouse button and move the mouse to pan.  
> **Tip:** You can also nudge the canvas using Ctrl + arrow keys, or reset canvas zoom, position, and rotation by pressing Zero (not numpad Zero).

### How to Draw
Making a brush stroke is similar to Paint.Net. Panning is also automatic when drawing beyond the visible screen. The brush indicator will be hidden when drawing.
> **Note:** Currently, when _Rotate With Mouse_ is checked, clicking and releasing without moving the mouse will not stamp the brush.  

### Drawing With a Selection
If you select a region before opening the plugin, you will see everything around that area darkened. Changes you make in the darkened area will be discarded when you apply the plugin, since only the selected pixels are affected. The white area in the image below is the selected area.  

![Selection on Canvas](http://i.imgur.com/Je9LrXr.png)

### Setting the Canvas Background
You can right-click the canvas to open a dialog that lets you set the color of the background for transparent regions (white rectangle). It can be transparent, white, black, the grey canvas background color, or replaced by the image on the clipboard.

> **Tip:** When working with multiple layers, to see the layers underneath the current layer, merge them down before opening the plugin, copy the merged layer, and undo the merge. Now that it's on the clipboard, open the plugin and right-click to set the image on the clipboard. You can now see the layers underneath the current layer.

![Canvas Background Options](https://i.imgur.com/YoK7oqt.png)

## Tools
The tools located above the normal settings let you switch between various applications. From left-to-right, the tools are: Brush, Eraser, Color Picker, Set Origin.

![Tools](https://i.imgur.com/OUitMMx.png)

*Brush*: Allows you to draw on the canvas. This is the default tool when starting the plugin.
> **Tip:** Press B to switch to the brush tool.

*Eraser*: Works exactly like the brush, except it erases wherever you draw. Instead of erasing to be fully transparent, this tool erases to reveal the image as it originally was when first starting the plugin. (Use the brush tool at full transparency in overwrite blend mode for typical erase behavior.)
> **Tip:** Press E to switch to the erase tool.

*Color Picker*: Replaces the current color with the color on the canvas where the user clicks, then switches to the previous tool. When this tool is active, left click anywhere on the canvas to copy the color at that point.
> **Tip:** Press K to switch to the color picker tool.

*Set Origin*: Used exclusively with symmetry modes, this tool lets you change the point of symmetry. See the section below.
> **Tip:** Press O to switch to the set origin tool.

## Tools - Set Symmetry Origin
When this tool is active, a crosshair will be displayed to show the symmetry origin (default is centered). Unless a symmetry mode is active, the crosshair will disappear when the tool is no longer selected.

![Symmetry Origin Crosshair](https://i.imgur.com/KKf6tx0.png)

For all symmetry modes except multi-point ("Symmetry: At Points"), you can click to change the symmetry origin.

For multi-point symmetry, left-clicking adds a point and right-clicking near a point removes it. Press Ctrl + Right click to remove all points in symmetry origin mode with multipoint symmetry. Below is an example of drawing with multi-point symmetry.

![multi-point symmetry drawing](https://i.imgur.com/Tjl1Fpf.png)

## Sections
Each section has its own settings.  
*Basics*: Contains basic brush attributes and canvas controls.

*Special Settings*: Contains specific options and modes, like drawing with symmetry, rotating with the mouse, and minimum draw distance.

*Jitter - Basics*: Sliders that cause basic attributes of the brush to be randomly different as you draw.

*Jitter - Color*: Sliders that cause the color of the brush to be randomly different as you draw.

*Shift - Basics*: Sliders that cause basic attributes of the brush to continually increase or decrease as you draw.

*Tablet - Assign Pressure*: Sliders that change the way the brush behaves depending on how much pressure is applied by a drawing pen.

*Settings - Brush*: Buttons to define and delete custom brushes.

![Sections](https://i.imgur.com/b6kPxyP.png)

## Basics Section

![Basics section](https://i.imgur.com/1sna560.png)

*1: Canvas Zoom*: This is how far zoomed in the current image is. 100% is normal. Larger values mean you've zoomed in much closer to the image and smaller values mean you've zoomed away.
> **Tip:** Use Ctrl + Mouse Wheel, or Ctrl with the plus and minus keys (not numpad) to zoom in and out.

*2: Canvas Angle*: This is the orientation of the canvas. Tablet users may find it useful to rotate the canvas rather than make brush strokes at certain angles on their tablet.
> **Tip:** Use Shift + Mouse Wheel to rotate.

*3: Brushes*: This box shows the available brushes (a brush is a collection of settings). Click one to replace the current settings with that brush's settings. The Delete Brush button is only available when a non-default brush is selected.

*4: Brush Images*: This box shows pictures of the current brush you use to draw with. Click a picture to make it your active drawing brush. If you hover the mouse over a brush, it will display its name if it's a built-in brush, otherwise it shows where the brush was loaded from.  
> **Tip:** If a brush is added without any transparency in it, the brightness of the image will be used to compute transparency, which works well with black-and-white images. If there is any transparency at all, the existing transparency will be used instead.

*5: Add Brush Images*: Clicking this button opens a dialog box that lets you browse your computer for images to add as brushes. Images added will appear later when opening the plugin (and can be removed from Custom Brush Locations). When images are added, they appear at the bottom of the list. It supports the very common formats, including limited support for photoshop brushes (.abr).

*6: Colorize Brush*: To use the colors in a brush image instead of replacing it with the active color, turn off colorize brush. Example below.
> **Note:** Color-related options will be disabled or hidden while this is off. Transparency options will still be present.

![Colorize brush off](https://i.imgur.com/c2svRkX.png)

*7: Brush Color*: Clicking this button opens a dialog box that lets you choose the color to use for the brush.

*8: Blending Mode*: This dropdown lets you change the blending mode used by the brush tool when drawing.
- Normal mode: same as Paint.Net's Normal blend mode. It acts as usual.
- Overwrite mode: same as Paint.Net's Overwrite blend mode. Brush strokes replace the transparency with the chosen transparency.

*9: Brush Transparency*: How transparent the brush stroke is. For example, at 255 transparency without any special blend modes, you won't see anything when you draw. At 0 transparency, the brush will be stamped at its normal opacity. At 128 transparency, it will appear half-transparent.
> **Tip** You can hold Ctrl + A while moving the mouse wheel up and down to increase and decrease the transparency of the brush. Alternatively, Hold A and use [ to increase or ] to decrease it, and hold Ctrl to do it faster.

*10: Brush Rotation*: This is the tilt of the brush, which goes from -180 to 180 degrees. Negative tilt rotates the image counter-clockwise and positive tilt rotates it clockwise.
> **Tip** You can hold Ctrl + R while moving the mouse wheel up and down to tilt the brush counter-clockwise and clockwise; respectively. Alternatively, Hold R and use [ to increase or ] to decrease it, and hold Ctrl to do it faster.

*11: Brush Size*: This determines how large the brush is (in pixels). You can see this by hovering the mouse over the canvas and looking at how large the rectangle is.
> **Tip** You can hold Ctrl + S while moving the mouse wheel up and down to increase and decrease the brush size; respectively. Alternatively, use [ to increase or ] to decrease it, and hold Ctrl to do it faster.

## Special Settings Section

![Special settings section](https://i.imgur.com/c63TYql.png)

*1: Minimum Draw Distance*: The mouse must move a certain number of pixels away from the last position that the brush was stamped at in order to stamp the brush again. This has the effect of making dotted trails as the mouse moves. When minimum draw distance is nonzero, a red circle will be displayed around the mouse with a size equal to the minimum draw distance, as a useful visual indicator. As soon as you cross the circle boundary, the brush will be stamped again.
> **Tip:** With Brush Density set to 0, this setting lets you control exactly in pixels the amount of space between the centers of two brush stamps.

*2: Auto Manage Brush Density*: When true, the brush density slider will be disabled and automatically update based on the current brush size at any time. At brush size 1, if the brush density is auto-managed, the Jagged smoothing mode will be used to ensure a clean line when drawing (otherwise, it would be oddly transparent where the brush is stamped between pixels, due to sub-pixel rendering).

*3: Brush Stroke Density*: Controls the amount of space between brush stamps, as a fraction of the brush's size. A density of 1 is the full brush width, 2 is half the brush width (so twice as dense), 3 is a third the brush width and so on. This allows lines to remain smooth when the mouse is moved quickly, though they may be angular. A brush density of 0 is special and means that as long as the mouse is moving, the brush will be stamped. This mode doesn't draw uniformly, so it may become dotty based on lag and mouse speed.

*4: Brush Smoothing*: This setting controls how anti-aliasing is applied to each brush stroke. When you click on the button, a list drops down with options to choose the anti-aliasing amount.
- High: If the brush is resized or scaled while drawing, it uses a slow cubic filter that produces smoothed results.
- Normal: If the brush is resized or scaled while drawing, it uses a fast linear filter that at small sizes may produce pixelated results.
- Jagged: If the brush is resized or scaled while drawing, it uses a very fast nearest neighbor filter that will definitely be pixelated.
> **Tip:** The jagged smoothing mode is the ideal mode for creating pixel art. Note that jagged mode will not remove smooth edges in the brush image.

*5: Symmetry Mode*: This enables symmetrical drawing around an origin point (which you can change with the Set Origin tool) which duplicates your drawings in a few different ways. While enabled, the symmetry origin guide will be overlayed on the canvas for easier use.
- Horizontal, Vertical, Both: Draws the brush stroke across the horizontal or vertical line of the origin point, or both.
- At Points: Draws the brush stroke at offset locations from itself. The points will be overlayed on the canvas for easier use. You must use the Set Origin tool with multipoint symmetry on to set these points.
- Radial: Draws the brush stroke at radial offsets from the origin point, like wheel spokes.

*6: Rotate With Mouse*: When this checkbox is active, the current brush will be rotated to follow the motion of the mouse. It's assumed that if the image looks like it points somewhere that it must point to the right for this to work properly. If the image doesn't point to the right, change the brush rotation under the Basics section until it does.

*7: Lock Alpha*: When this checkbox is active, the alpha channel is locked so it cannot change. This can be useful when you only want to change the colors in the image without affecting the transparency, like when you have black text on a transparent background and you want to color it.  

## Jitter Tab

Every time the mouse moves as you draw, a number between 0 and the displayed value for one of these settings is generated. That number is used to change the default setting. This has the effect of visually 'jittering' the brush as you draw.

*Random Min Size*: As you draw, the size of your brush is randomly reduced by the number generated from 0 to the shown value.  
![Random Min Size](http://i.imgur.com/XUB0Qp9.png)

*Random Max Size*: As you draw, the size of your brush is randomly increased by the number generated from 0 to the shown value.  
![Random Max Size](http://i.imgur.com/ieH97uS.png)

*Random Rot to Left*: As you draw, the brush is randomly tilted counter-clockwise by an amount of degrees equal to the number generated from 0 to the shown value.  
![Random Left Rotation](http://i.imgur.com/WrxWggM.png)

*Random Rot to Right*: As you draw, the brush is randomly tilted clockwise by an amount of degrees equal to the number generated from 0 to the shown value.  
![Random Right Rotation](http://i.imgur.com/4G4YfSH.png)

*Random Min Alpha*: As you draw, the brush is randomly made more transparent by the % equal to the number generated from 0 to the shown value.  
![Random Min Alpha](http://i.imgur.com/5nhtRke.png)

*Random Max Alpha*: As you draw, the brush is randomly made more opaque by the % equal to the number generated from 0 to the shown value.  
![Random Max Alpha](http://i.imgur.com/oalYn7E.png)

*Horizontal Spray*: As you draw, the brush is horizontally translated by some % of pixels equal to the number generated from 0 to the shown value. It acts like a horizontal spray can.  
![Horizontal Spray](http://i.imgur.com/IDmesvk.png)

*Vertical Spray*: As you draw, the brush is vertically translated by some % of pixels equal to the number generated from 0 to the shown value. It acts like a vertical spray can.  
![Vertical Spray](http://i.imgur.com/drdPZEG.png)

## Color Tab
These options work like the options in the Jitter tab, but deal with the color of the brush. These options have no effect if Colorize Brush is off.

*Random Min Red*: As you draw, the amount of redness in the image is randomly decreased by the number generated from 0 to the shown value.  
![Random Min Red](http://i.imgur.com/WLVqh24.png)

*Random Max Red*: As you draw, the amount of redness in the image is randomly increased by the number generated from 0 to the shown value.  
![Random Max Red](http://i.imgur.com/dBCPtQA.png)

*Random Min Green*: As you draw, the amount of greenness in the image is randomly decreased by the number generated from 0 to the shown value.  
![Random Min Green](http://i.imgur.com/nDjR8Gc.png)

*Random Max Green*: As you draw, the amount of greenness in the image is randomly increased by the number generated from 0 to the shown value.  
![Random Max Green](http://i.imgur.com/GNidEIg.png)

*Random Min Blue*: As you draw, the amount of blueness in the image is randomly decreased by the number generated from 0 to the shown value.  
![Random Min Blue](http://i.imgur.com/uwCKX6u.png)

*Random Max Blue*: As you draw, the amount of blueness in the image is randomly increased by the number generated from 0 to the shown value.  
![Random Max Blue](http://i.imgur.com/fez0jMB.png)

## Other Tab
*Size Shift*: Every time the mouse moves as you draw, the size of the brush is increased or decreased by the chosen amount. When the size of the brush is as large as allowed, it begins to shrink, and vice versa.  
![Size Shift](http://i.imgur.com/fo588e0.png)

*Rotation Shift*: Every time the mouse moves as you draw, the brush tilts by the chosen amount. It tilts clockwise if the amount is positive, or counter-clockwise instead. It can tilt indefinitely in one direction.  
![Rotation Shift](http://i.imgur.com/55yctlM.png)

*Alpha Shift*: Every time the mouse moves as you draw, the transparency of the brush increases or decreases by the chosen amount. If it becomes fully transparent, it begins to become opaque again, and vice versa. "Alpha" is another name for transparency.  
![Alpha Shift](http://i.imgur.com/Wwcm0od.png)

*Minimum Draw Distance*: The mouse must move a certain number of pixels away from the last position that the brush was applied at in order to apply the brush again. This has the effect of making dotted trails as the mouse moves.  
![Minimum Draw Distance](http://i.imgur.com/hrrwwtu.png)

*Rotate With Mouse*: When this checkbox is active, the current brush will be rotated to follow the motion of the mouse. It's assumed that if the image looks like it points somewhere that it must point to the right for this to work properly. If the image doesn't point to the right, change the brush rotation under the Controls tab until it does.  
![Rotate With Mouse](http://i.imgur.com/d1A0ckj.png)

*Lock Alpha*: When this checkbox is active, all changes in transparency are discarded when you finish a brush stroke by releasing the left mouse button. This can be useful when you only want to change the colors in the image without affecting the transparency, like when you have black text on a transparent background and you want to color it.  
![Lock Alpha](http://i.imgur.com/5VMo2qv.png)

*Symmetry*: You can set symmetrical drawing on so that as you draw, your drawings are mirrored horizontally, vertically, or radially. It makes drawing symmetrical objects, like butterflies, much easier.  
![Symmetry](http://i.imgur.com/lfirHk1.png)

*Clear Custom Brushes*: Clicking this button will discard all brushes that you have added. If you use the option to automatically add images from select locations when the plugin starts, it will not change that setting.  
![Clear Custom Brushes](http://i.imgur.com/nujiW58.png)

*Clear Settings*: Clicking this button will discard all settings saved between uses of the plugin and revert them to their original values. Use this if you make a change in the settings and can't find it, or if you want to start over.  
![Clear Settings](http://i.imgur.com/Z5kBKvX.png)

*Brush Smoothing*: This setting controls how anti-aliasing is applied to each brush stroke. When you click on the button, a list drops down with options to choose the anti-aliasing amount. Higher amounts increase the amount of blur around the edges (also called anti-aliasing) to prevent a jagged appearance. The *jagged* option uses no anti-aliasing, so edges may appear jagged if the brush has sharp edges.  
![Brush Smoothing](http://i.imgur.com/W1G8SPn.png)

*Custom Brush Locations*: Clicking this button opens a dialog box that allows you to define locations to look for brushes when the plugin loads. All images specified will be loaded if possible, and images from each directory will be loaded if possible. Loading large amounts of images can lead to lag when the plugin is opened.  
![Custom Brush Locations](http://i.imgur.com/xPglGMw.png)

*Preferences Dialog*: This is the dialog that opens when the *Custom Brush Locations* button is clicked. It has a textbox where you can type in brush locations. Alternatively, you can click 'Add Folder' to add a directory to search through for images when the plugin loads. All images found will be added to the list of brushes if possible.

*Load Default Brushes?*: In the preferences dialog, if this is checked, the plugin will load default brushes when it begins. If no custom brushes are loaded and default brushes are not loaded, the circle brush will be loaded anyway.  
![Preferences](http://i.imgur.com/4hhS5Nv.png)

## Undo, Redo, Ok, Cancel
![undo, redo, ok, cancel](https://i.imgur.com/qWbUKIa.png)

*Undo and Redo*: Each brush stroke is saved as an image to a temporary location on your computer. Once you have made a brush stroke by clicking and releasing the mouse, you may undo that stroke. Any brush stroke you undo can be redone with redo, but if you make a new brush stroke after undoing old ones, those ones are lost and cannot be redone.
> **Tip** You can press Ctrl + Z to undo a brush stroke and Ctrl + Y or Ctrl + Shift + Z to redo one.

*Ok and Cancel*: Once you're done with the plugin, click the Ok button to apply all changes from the plugin and close it. Click cancel to discard those changes instead. You can also press enter to apply the plugin, or escape to cancel it. All settings are saved between uses of the plugin when changes are saved.
> **Tip:** Pressing enter or escape after making changes when the button is not focused will prompt if you want to return or not.