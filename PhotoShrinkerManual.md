# PhotoShrinker Manual

PhotoShrinker makes photo files smaller. You can shrink one photo, or a group of photos, to a size that is easy to send by email.

## Important: PhotoShrinker only reduces the size

PhotoShrinker never makes a photo bigger.

You pick a target size. PhotoShrinker compares the target size with the longest side of the photo.

- If the photo is larger than the target size, PhotoShrinker shrinks it.
- If the photo is the same size as the target, or smaller, PhotoShrinker does not change it. The status bar shows the message: "Image is ..., which is smaller than the size requested. Not resized."

For example, a photo that is 600 pixels wide will not shrink to 800. It stays as it is.

PhotoShrinker also keeps the shape of the photo. It reduces the width and the height by the same amount. A photo that is 1600 by 1200 becomes 800 by 600 when you pick 800. It does not become square.

## The main window

The main window has two tabs:

- **Resize One Photo** — shrink one photo.
- **Resize Several Photos** — shrink a group of photos from a folder.

At the bottom of the window are two buttons:

- **Cancel** — stops a group of photos that is being shrunk.
- **Close** — closes the program.

A status bar at the bottom of the window shows messages about what the program is doing.

## Shrink one photo

1. Click **1 Choose a Photo...**. A file window opens.
2. Go to the folder that holds your photo. Click the photo. Click **Open**.
3. The photo appears in the preview area, and its name appears above it.
4. Pick a size from the list: 800, 640, 512, 400, 1024, 1280 or 2048.
5. Click **3 Resize the Photo**.

PhotoShrinker saves the smaller photo in the same folder as the original. It adds a suffix to the name to show the size. For example, `Holiday.jpg` shrunk to 800 becomes `Holidayx800.jpg`. The original photo is not changed.

The status bar shows the new size and the new file name.

### If the smaller photo already exists

If a file with the suffix already exists, PhotoShrinker asks you first. It says the photo has already been shrunk to this size. Click **Save** to replace the old file, or **Cancel** to keep it. The default button is Cancel.

### Preview options

- **Shrink Preview to Fit** — when this box is checked, the preview shows the whole photo inside the window. When it is not checked, the preview shows the photo at full size. You can then drag the photo with the mouse to look at other parts of it. Scroll bars appear when the photo is larger than the window.
- Changing the window size, or dragging the edge of the preview area, updates the preview.

## Shrink several photos

1. Click **1 Choose Photos...**. A file window opens.
2. Go to the folder that holds your photos. Select the photos. Hold Shift or Ctrl to select more than one photo. Click **Open**.
3. The photos appear in a list on the left, in name order. Click a name to see a preview of that photo on the right, with the name above it.
4. Pick a size from the list. All photos in the group get the same size.
5. Click **3 Resize the Photos**.

A progress bar shows how many photos are done. The list shows each photo as it is shrunk.

You can click **Cancel** while the group is being shrunk. PhotoShrinker stops and tells you how many photos it has shrunk.

When the group is finished, the status bar says "All images resized successfully." If some photos could not be shrunk, the status bar says how many were shrunk.

If one photo in the group is smaller than the target size, PhotoShrinker skips it and goes on to the next photo.

## Photos that are already shrunk

PhotoShrinker marks a photo as already shrunk when its name has `x` followed by up to four digits before the extension. Examples are `beachx800.jpg` and `dogx1024.png`.

PhotoShrinker does not show these photos when you choose photos. This stops you from shrinking a photo two times. If you pick a group and some photos are already shrunk, PhotoShrinker removes them from the list. The status bar says "Some resized images have been removed from the list."

If you pick one photo that is already shrunk, PhotoShrinker does not open it. The status bar says "Select an image that has not been resized."

## The photo choice window

PhotoShrinker uses its own window to choose photos.

- **Folder box** — shows folders you have used before. The newest folder is at the top. Pick a folder from the list to see its photos.
- **Browse button (Folder...)** — opens a standard window to pick a new folder.
- **Up arrow button** — goes to the parent folder.
- **Icon size box** — changes the size of the photo pictures in the list.
- **Photo list** — shows folders first, then photos. Double-click a folder to open it. Photos show a small picture of the image.
- **Progress bar** — shows the program is reading the photos in the folder.
- **Open** — gives the selected photos to the main window. If nothing is selected, the status line says "No Photos selected". If no folder has been shown yet, Open shows the folder at the top of the folder list.
- **Cancel** — closes the window. If the program is still reading a folder, Cancel stops the reading first.

PhotoShrinker shows these photo file types in the window: JPG, PNG, GIF, SVG and TIF. It does not list files with other extensions.

The window remembers the last 24 folders you used. It saves them in your user settings. The list is there the next time you open the window.

## Menus

The **File** menu has:

- **Report Image Formats** — shows the image types the program can read in the status bar.
- **Report Library Paths** — shows the program's library folders in the status bar. This is for solving problems.
- **Quit** — closes the program.

The **Help** menu has:

- **About...** — shows the About box. It shows the program name, the version, the copyright and the license. It also says that PhotoShrinker is written with the Qt Creator and the Qt Framework. The About box also cannot open while a group of photos is being shrunk.

## Messages

PhotoShrinker tells you what happens in the status bar:

- **Image read. Size (w,h)** — the photo opened, with its width and height.
- **Image resized to: (w,h) path** — the photo was shrunk, with its new size and new file name.
- **Image not resized.** — you did not replace an old file, or the photo is too small to shrink.
- **Error resizing the image.** — the program could not make the smaller photo.
- **Error saving image. Is it readonly, or on a CD-ROM?** — the program could not write the new file. The folder may be read-only, or the file is on a disc that cannot be written.
- **Error reading image: path** — the program could not read a photo in the group. The group stops at this photo.
- **Open an image first.** — you clicked "3 Resize the Photo" before you chose a photo.
- **Open some photos first.** — you clicked "3 Resize the Photos" before you chose a group.
- **Previewing: path** — this is the photo in the preview area.

## License

PhotoShrinker is free software. It is licensed under the GNU General Public License. See `PhotoShrinker/gpl.txt` and `LICENSE` for the full text.
