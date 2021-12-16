## How to add new content
- To add new embedded brushes, add to Resources.Designer.cs and add to the
list in the form's code-behind constructor method.  
- To add new controls, add to the form designer. Then, set up MouseEnter for
tooltip and ValueChanged for trackbars. Verify tab index flow for all controls. Trackbars with text labels will need to update the text in ValueChanged. All text and tooltips should be registered
through the Localization resources file.  
- To add a new persistent setting, add to PersistentSettings class and its
constructors. In form's code-behind, add to InitInitialToken(),
InitTokenFromDialog(), and InitDialogFromToken().

## Future Features and Considerations
- Tutorials, support more locales
- Scrollbars for panning
- Smooth drawing (track last mouse position, refresh it on zoom or pan, and lerp()).
- Draw a transparent version of the brush or draw the brush outline instead of a rectangle
- Add more blend modes
- Add "on brush stroke" for dynamic behavior triggers
- Add distance from stroke start, speed, direction, time, and interval time as for dynamic behavior strength
- Add tablet pressure curves and adjustable deadzones to the main tablet pressure reading
- Add non-linear tablet pressure curves to each dynamic behavior
- Add hue shifting and shifting to a specific color as dynamic behavior targets
- Blend modes besides just overwrite mode
- Save the last viewed directory for adding brushes
- Save the custom color palette in colors dialog
- While a drawing is in progress, store it on a separate layer. This opens avenues for improving undo/redo, applying blending and overwriting, and so on.