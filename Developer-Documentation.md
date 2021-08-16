## Future Features and Considerations
- Tutorials, support more locales
- Scrollbars for panning
- Save settings per-brush, persist settings between sessions, save/load/delete setting presets
- Smooth drawing (track last mouse position, refresh it on zoom or pan, and lerp()).
- Show rotation on the square with a triangle indicating which direction is up OR get and draw the brush outline, which could be intensive
- Overhaul the jitter tab to use dynamic behaviors which execute while drawing or when you start a stroke. A behavior sets, jitters or shifts an attribute (red, green, blue, hue, saturation, value, alpha, rotation, size, x pos, y pos, position with mouse, position with mouse +90 deg) with a constant or value (based on distance from stroke start, speed, direction, tablet pressure). Position with mouse is parallel to mouse direction and perpendicular to position with mouse +90 degrees. Jitter and shifting an attribute is only available while drawing. Shifting also has an interpolation type [linear, quadratic, cubic], start/end range specified as a percent, and an end behavior when the value reaches min/max range, in which hue and rotation loop and everything else reverses.
- Blend modes (including overwrite mode)
- Save the last viewed directory for adding brushes
- Save the custom color palette in colors dialog
- Some way to set the rotation origin, which is currently the center of the image.
- While a drawing is in progress, store it on a separate layer. This opens avenues for improving undo/redo, applying blending and overwriting, and so on.
- Consider setting presets and a button to reset to default.
- GPU acceleration

## Refactoring
- Look for TODO stuff left over and do it.
- Move all the fancy customized code out of the Designer file and into an
appropriate model.

## Change Log
### Version 2.3
- _bugfix_ Canvas DPI issue fixed where the background image size shown wasn't constrained to the canvas proportions
- _bugfix_ Updated to work with the next release of paint.net 4.3

### Version 2.0
- _new_ Added options to jitter hue, saturation, and value
- _tweak_ Adjusted the layout of the jitter tab controls

### Version 1.9
- _new_ Added a color picker so users can select colors from the canvas.

### Version 1.8
- _new_ Brush density option in Other tab to control how often the brush is repeated. This highly affects how drawing behaves. 10 by default. Set to 0 to turn off speed control.
- _tweak_ Clipboard background now fills in transparent regions with a checkerboard pattern.

### Version 1.7
- _new_ Bigger image view for selecting brushes, and "add brushes" is now shown as a button.
- _bugfix_ Transparency darkening issue is gone.
- _tweak_ The interface is no longer paused while loading brushes.
- _tweak_ Removed random max alpha due to lack of use and bad functionality. You can use random min alpha instead.
- _tweak_ Hold control and use left mouse to pan image instead of middle mouse button. Now displays a hand icon when holding control.
- _tweak_ maximum brush size increased to 1000 by request. It may lag.
- _tweak_ Default brushes load in reverse order.
- _tweak_ Settings are now saved to a file instead of Windows registry for portable PDN.

### Version 1.6
- _new_ Added Photoshop brush file support (.abr)
- _tweak_ Additional shortcuts. Hold [ and ] to increase/decrease brush size. Hold Ctrl to speed it up. Hold R or A to affect rotation/alpha instead.

### Version 1.5
- _new_ Radial symmetry options are now available, from 3-pt to 12-pt radial drawing.

### Version 1.4
- _new_ Added symmetry options under the Misc. brush options section.
- _new_ Added a horizontal 'line' brush as a variation of the line from version 1.0.
 
### Version 1.3
- _new_ Added a Preferences button.
- _bugfix_ Rotation scaling is fixed.
 
### Version 1.2
- _new_ The user's selection is now visible.
- _new_ The user can right-click the canvas to set the background color, or use the image on the clipboard.
- _tweak_ The brush is now square to accurately fit the drawn image.
- _tweak_ Use the middle mouse button to pan the image now.
- _tweak_ Zooming in and out is much faster.
 
### Version 1.1
- _new_ Implemented the "Lock Alpha" feature. It affects each full stroke, so you'll see it when you release the mouse.
- _bugfix_ Non-square images are padded to be square so they rotate properly.
- _bugfix_ With "rotate to mouse" turned on, the first click is now ignored so mouse angle can be calculated.
- _bugfix_ Loading, undo, and redo don't have transparency issues any more. Finalizing and drawing still do.
- _tweak_ Brush size scaling (Ctrl + S + Mousewheel) is more responsive.
- _tweak_ Min draw distance now respects your zoom level, so it's the same distance across your image.

## How to add new content
- To add new embedded brushes, add to Resources.Designer.cs and add to the
list in the form's code-behind constructor method.  
- To add new controls, add to the form designer. Then, set up MouseEnter for
tooltip and ValueChanged for trackbars. Trackbars with text labels will need
to update the text in ValueChanged. All text and tooltips should be registered
through the Localization resources file.  
- To add a new persistent setting, add to PersistentSettings class and its
constructors. In form's code-behind, add to InitInitialToken(),
InitTokenFromDialog(), and InitDialogFromToken().  