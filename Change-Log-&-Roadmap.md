## Change Log
### Version 4.0
- _new_ Global command lookup/execution invoked with /
- _new_ Customize keyboard shortcuts dialog, exposing all of it including action data
- _new_ Supports user secondary color
- _new_ Themeing for light/dark mode added to Options menu
- _new_ Generated palettes (between primary/secondary colors) and user palettes
- _new_ Added a line tool
- _new_ Added a clone stamp tool (has issues)
- _tweak_ Rewritten UI supporting dark mode, Blender-inspired sliders, a nice color wheel
  - _tweak_ Changed the lock alpha/rgb/hsv checkboxes to toggle buttons with lock/unlock icons
  - _tweak_ Changed trackbars to sliders + directly type values while hovered, enter to confirm
  - _new_ Button to save current brush settings
  - _tweak_ Keyboard shortcuts in tooltips are dynamic, showing all shortcuts + user shortcuts
  - _tweak_ Many important functions moved to top menubar and Options button + these new functions:
    - _new_ "Reset canvas" action
    - _new_ In canvas background, "Use clipboard as image only if same size"
    - _new_ Brush indicator can be a brush preview
    - _new_ Show symmetry lines when in use
    - _new_ Show the circle for minimum draw distance when in use
    - _new_ Color picker copies transparency
    - _new_ Color picker switches to last tool when used
    - _new_ Remove brush image paths when not found
    - _new_ Don't ask to confirm when closing/saving
- _tweak_ Canvas zoom shortcut snaps to 100% when passing by it
- _tweak_ Brush rotation shortcuts go by 15 instead of 20 by default
- _tweak_ Shortcut system allows mouse wheel, any number of keys
- _tweak_ Settings are now in Documents/paint.net User Files and stored as .json
- _tweak_ Ctrl+left click to pan was removed
- _bugfix_ Color picker is now pixel-perfect for unrotated canvases (still wrong on rotated canvases)
- _bugfix_ User color is correctly restored with saved brushes

### Version 3.3
- _new_ Added an effect dropdown to select and apply filter effects using the brush. Certain incompatible effects are blacklisted
- _tweak_ Significant speed increases for larger brush drawing due to parallelization

### Version 3.2
- _new_ Added brush opacity. Brush transparency is now called brush flow. They work together
- _new_ All remaining paint.net blend modes added. They work with channel locks. Works in all modes except eraser tool
- _new_ Added RGB and HSV channel locks. Works in all modes
- _new_ Added a dither drawing mode under special settings. Works in all modes
- _new_ A default square brush was added
- _tweak_ Uses user's primary color and alpha every time the plugin loads
- _tweak_ Recolor brush preset changed to use saturation and hue channel locks
- _tweak_ Max draw distance seemed restrictive; increased to 500
- _tweak_ Pressure is interpolated between applications of a brush stroke based on brush density. Smoother
- _tweak_ Shortcuts updated for: brush flow, opacity, rotation, panning, tool shortcuts, zoom
- _bugfix_ Erase mode now respects seamless drawing

### Version 3.1
- _tweak_ Smoothing: Jagged now forces everything to be drawn with aliasing; pixels will be fully transparent or opaque/the chosen brush transparency
- _tweak_ the default smoothing method has changed to Normal

### Version 3.0

- _new_ Tablet pressure sensitivity for Huion/Wacom via WinTab
- _new_ Manage custom brushes
- _new_ Canvas rotation
- _new_ Added a toolbar to switch tools more easily. Color picker now switches to last tool after use
- _new_ Added the eraser and set symmetry origin tools
- _new_ Added multi-point symmetry origin
- _new_ HSV mixing options for uncolorized brushes
- _new_ Seamless drawing mode
- _new_ Checkbox to change brush density based on brush size automatically
- _new_ Added visual guides for symmetry modes, for setting symmetry origin, and for using min draw distance
- _tweak_ Updated the brushes to increase Big Dots and make everything a red-to-black gradient for easier HSV mixing
- _tweak_ Major performance increase for small brush drawing
- _tweak_ Made window resizeable, moved tooltips, expanding buttons replace tabs, moved undo/redo/ok/cancel
- _tweak_ Added prompt for exit on keypress of escape/enter if button is unfocused
- _tweak_ Adding brushes with the add brushes button adds them permanently instead of temporarily
- _tweak_ Brush images are reloaded after the brush image directories options are changed
- _tweak_ Zoom keyboard shortcut goes in/out by 2x or 0.5x for better zooming, and zooms to mouse
- _tweak_ Panning does not constrain to the edges of the image
- _tweak_ Alpha slider now goes to 255
- _tweak_ Invalid colorize options are hidden or disabled when colorized brush is off
- _tweak_ Canvas is drawn more smoothly when zoomed out, with the half-pixel mode set
- _tweak_ the brush color button's BackColor ignores alpha as it should
- _tweak_ on first run, the user's transparency is also copied
- _tweak_ the zoom point now clamps to canvas edges to prevent zooming off-screen, and re-centers if entirely off-screen
- _bugfix_ Corrected lock alpha and undo/redo transparency errors
- _bugfix_ The canvas no longer flickers when zooming
- _bugfix_ "Rotate with brush" draws on mouse up if the user never moved it far enough to stamp it

### Version 2.0.3
- _bugfix_ Fixed Canvas DPI issue where background image size shown wasn't constrained to canvas proportions

### Version 2.0.2
- _bugfix_ The BrushFactorySettings.xml file will be created if possible, instead of displaying an error message

### Version 2.0.1
- _bugfix_ Crash fix for unknown settings path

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
- _tweak_ The interface is no longer paused while loading brushes.
- _tweak_ Removed random max alpha due to lack of use and bad functionality. You can use random min alpha instead.
- _tweak_ Hold control and use left mouse to pan image instead of middle mouse button. Now displays a hand icon when holding control.
- _tweak_ maximum brush size increased to 1000 by request. It may lag.
- _tweak_ Default brushes load in reverse order.
- _tweak_ Settings are now saved to a file instead of Windows registry for portable PDN.
- _bugfix_ Transparency darkening issue is gone.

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
- _tweak_ Brush size scaling (Ctrl + S + Mousewheel) is more responsive.
- _tweak_ Min draw distance now respects your zoom level, so it's the same distance across your image.
- _bugfix_ Non-square images are padded to be square so they rotate properly.
- _bugfix_ With "rotate to mouse" turned on, the first click is now ignored so mouse angle can be calculated.
- _bugfix_ Loading, undo, and redo don't have transparency issues any more. Finalizing and drawing still do.

## Roadmap
Known current work:
- Add multi-image brushes. This work requires associated dynamic behaviors to be meaningful
- A plugin system with GUI integrations and bound controls for user interaction
- Generalize bundle loading and handle import/export

There is no set roadmap at the moment. Supporting layers is a high priority, but layer data can't be written and recreating layers is both exhausting and doomed since there's no sane way to save them. Defining selections is also highly useful, but that work loses half its importance without layers.

The _feasible_ high-priority considerations largely center around more dynamic behaviors, better tablet integration, multi-image brushes, and a customizable high value right-click menu

- Support tablets alternatively through the Windows Ink API, and add tablet button shortcut handling
- All brush images currently copy to a temp directory on load. Recreate only when the brushes un-virtualize.
- Reintroduce the right-click canvas menu as a high value customizable one that has recent colors / brushes / brush images

## Roadmap - Future ideas
These items can be completed at any time as convenient along the way to the major items. Some of them may happen, while others might not.

**Dynamism**
- Add "on brush stroke" for dynamic behavior triggers
- Add distance from stroke start, speed, direction, time, and interval time for dynamic behavior strength
- Add tablet pressure curves and adjustable deadzones to the main tablet pressure reading
- Add non-linear tablet pressure curves to each dynamic behavior
- Add hue shifting and shifting to a specific color as dynamic behavior targets

**New concepts**
- Line, Bezier, and other shapes created via brush stamps
- Specialized pixel brushes including dithering and an arc tool
- Snapping to angles and grids that aren't 1px
- Smooth drawn position, mouse direction, or pressure sensitivity with the most recent X values
- Add color influence jitter
- Mix percent of canvas color at click point with brush color. Jitter & tab pressure options
- Lose x% of canvas color as you keep drawing (to simulate a dry brush). Jitter & tab pressure options
- Recreate the undo/redo stack, applying transforms to the brush stamp locations to losslessly rotate or scale
- Recreate the undo/redo stack to export an animation of it
- Implement this form of dynamic FX and similar: https://www.escapemotions.com/community/experiments/flame

**Usability**
- Automatic pixel grid display at 600%, a custom zoom, or never
- Scrollbars to pan more easily
- Allowing tablet buttons to be identified in custom shortcuts
- Undo/redo stack limit up to X images
- Simulate mouse click and positioning with tablet?
- Track errors and keep them in a readable log accessible by a small button
- Define brushes that don't change current brush image and/or color/alpha, rotation when selected
- Set a bool for active editing when the plugin starts, unset it on close, and if it's ever true when the plugin starts, assume an unexpected crash. Prompt the user if they want to save the auto-recovered image (last in undo stack from earlier)
- Try to automatically load a brush from filepath if it's not loaded, when selecting a brush that uses it
- Consider a way to rapidly create temporary brush images from the canvas (reintroduce temp brush handling, which definitely copies to a temp directory and sets filepath to it)
- Sort brushes into folders for quicker traversal. Best idea is put the options in a right-click context menu or dock them in a listview, or float the listview on mouse enter/focus. Having collapsing names in-line isn't so good

**Miscellaneous**
- Support major locales and actually reading current locale to select it