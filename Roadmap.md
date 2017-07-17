Current version is 1.4.
**Issues**  
Translucent pixels are darkened around the edges of the brush as it is applied, or when plugin changes are applied. Max darkening is at RGB of 128, 128, 128. Likely GDI+ internal error.
 
**Features to Add**  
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

**Features to Consider**  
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

**Refactoring** 
- Look for TODO stuff left over and do it.
- 
2.  Move all the fancy customized code out of the Designer file and into an
appropriate model.

3.  Move the Utils to the non-constructor, non-events methods, or move them
to Utils.

4.  If you're bored, look for alternatives to using the entire
PresentationCore dll just to read input keys.

5.  Find all the vital functionality in the cluttered wasteland of gui code
and extract it. You know, mvc or mvvm or stuff like that.


**Change Log**  


==============================================================================
Adding New Content:
==============================================================================

1.  To add new embedded brushes, add to Resources.Designer.cs and add to the
list in the form's code-behind constructor method.

2.  To add new controls, add to the form designer. Then, set up MouseEnter for
tooltip and ValueChanged for trackbars. Trackbars with text labels will need
to update the text in ValueChanged. All text and tooltips should be registered
through the Globalization resources file.

3. To add a new persistent setting, add to PersistentSettings class and its
constructors. In form's code-behind, add to InitInitialToken(),
InitTokenFromDialog(), and InitDialogFromToken().

For the next project: Filter Draw. Works similarly without colors; start of
each brush stroke session (beginning when mouse is down and ending when up) a
filter will be applied on a separate surface and the brush will draw the
region to expose it (in black and white) which is used as a transparency map
to apply the filter. There will also be blending modes, I think.