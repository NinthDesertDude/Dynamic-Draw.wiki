## Onboarding
Pull requests and improvements are much appreciated! Luckily, onboarding should be pretty simple. Fork this repository, download the code using `git fetch` with the URL, and make sure you always run visual studio in administrator mode because builds will need to move files to the paint.net folder on the C:/ drive which is usually blocked when not in admin mode.
> **Note**: If you installed paint.net to a special location, you'll have to change the output path in the build steps for yourself or copy the output files manually over. If you don't want to do it manually, you're stuck editing it every time you work with Dynamic Draw -- just be sure not to check in the edit (alternatively, leave the build steps intact and just make a .bat file for yourself that you can double-click to run that copies the files over).

To debug, make sure paint.net is running with the exact same build of the program. Then select `Debug -> Attach to Process` and select paintdotnet.exe. It will load symbols. Your breakpoints should be shown as solid afterwards; if not, do this again with the attach type as "Managed (.Net Core, .Net 5+)".

### Program structure
The WinForms program is called by Paint.Net from CreateConfigDialog in BrushFactoryEffect.cs. From there, DynamicDrawWindow.cs is opened, which defines almost all the interactivity.

#### How Drawing Works
Brush strokes begin in the mouse down event handler. They end in the mouse up event handler. The brush drawing occurs during mouse move (and mouse down for single clicks). It draws as lines between the previous point and the current, or continuously, depending on the brush density setting. When the brush is drawn, DrawBrush() is called to actually perform it. Increasingly often, DrawBrush ends up calling a lockbits method in Utils.cs. The main reason is that blend modes aren't supported by GDI+ and lockbits affords some special handling.

Brush opacity and blend modes use MergeImage to work. When in use, the current bitmap is copied to merged bitmap as the user begins a brush stroke. The affected rectangle area of each copy to bitmap is added to a list called mergeRegions. In the draw step, these are merged down and removed from the list (much faster than merging the entire image every time). This merge step performs the blend modes and opacity on everything in a staging bitmap (which everything is drawn to, except the eraser tool). On finishing a brush stroke, the staging bitmap is cleared transparent, and the merge bitmap is recomputed for the whole image and replaces the current.

#### How Loading Brush Images Works
InitBrushes() loads/reloads all brushes including defaults. ImportBrushImagesFromDirectories() loads thumbnails from the files. BrushImageLoadingWorker handles image loading asynchronously, displaying an image loading bar until complete. All thumbnails are loaded at once and sent to disk in a temporary folder, drawn only when visible in listviewBrushImagePicker.

Since listviewBrushImagePicker is virtualized, you can't directly modify the images property. You need to change the VirtualListSize property and the associated loadedBrushImages variable.

Brush images are identified by absolute filepath, and secondarily by name (true for all default brushes, which don't have separate filepaths).

#### How Keyboard Shortcuts Work
There are currently some shortcuts hardcoded in DynamicDrawWindow.cs, especially with the mouse wheel and in specific tool contexts since the shortcut manager doesn't consider either yet. Default shortcuts (and brushes) exist in PersistentSettings.cs.
- ShortcutTarget.cs identifies the action to perform
- ShortcutTargetDataType.cs identifies the data type of a number (or string) associated with the action
- KeyboardShortcut.cs identifies the key presses that trigger it, with target, target data type, and intent
- KeyShortcutManager.cs has the logic to fire shortcuts based on the current keys held

#### Considerations When Contributing
- Please add comments to your code with high-level understanding, reasons behind architectural choices, etc. and leave out boilerplate comments that only paraphrase.

- User-facing English should be in Localization/Strings.resx. If you need to concat two English strings together, make another in the localization file that does so like "{0} {1}" with an appropriate name so the order can be flipped as needed based on language word structure for foreign languages.

- If you add or move controls in the main window, adjust tab indexes and add a mouse enter event for tooltips. Try not to open the main window in the winforms designer; it will auto-change so many things that it likely won't run.

- Feel free to open an issue to discuss contributions or thoughts, or message the author on the paint.net forums.