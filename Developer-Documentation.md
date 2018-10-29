## Features to Add
- Make scrollbars automatically appear in display canvas area for scrolling
it up/down easier when zoomed in.
- Can't zoom into the mouse position yet. Would be nice.
- Publish extra brushes.
- Help, documentation, and tutorials.
- Handle localization.
- Presets.
- Brush strokes are drawn on a separate surface. Have a feature to mix only up
to 255 alpha. Colors are never overwritten once a pixel is fully opaque.
- Smooth drawing (track last mouse position, refresh it on zoom or pan, and lerp()).

## Features to Consider
- Color shifting
- Dynamics based on mouse speed or direction
- Brush strokes in overwrite mode instead of blending
- Dynamics based on a full stroke
- Save the last viewed directory for adding brushes
- Option to make lines between strokes with the image. Option to set the
density of the brush drawing like this.
- Some way to set the rotation origin, which is currently the center of the
image.
- Dynamics based on each brush stroke. Each stroke has beginning settings
and some incremental effect. At least consider alpha.
- While a drawing is in progress, store it on a separate layer. This opens
avenues for improving undo/redo, applying blending and overwriting, and so on.
- Hold a button to trigger mouse_move event continuously so the brush
redraws in-place.
- Consider setting presets and a button to reset to default.

## Refactoring
- Look for TODO stuff left over and do it.  
- Move all the fancy customized code out of the Designer file and into an
appropriate model.  
- Move the Utils to the non-constructor, non-events methods, or move them
to Utils.  
- If you're bored, look for alternatives to using the entire
PresentationCore dll just to read input keys.
- Find all the vital functionality in the cluttered wasteland of gui code
and extract it. You know, mvc or mvvm or stuff like that.

## Change Log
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
through the Globalization resources file.  
- To add a new persistent setting, add to PersistentSettings class and its
constructors. In form's code-behind, add to InitInitialToken(),
InitTokenFromDialog(), and InitDialogFromToken().  