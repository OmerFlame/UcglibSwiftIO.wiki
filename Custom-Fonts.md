# Adding Custom Fonts to Ucglib

This guide will help you convert most font formats to a format supported by Ucglib which you can load from SwiftIO's onboard SD card.

## Prerequisites:
* Any font of your choosing
* [FontForge](https://fontforge.github.io)
* A build of my fork of Oli Kraus's [bdfconv](https://github.com/OmerFlame/bdfconv) tool (compatible with Linux, Windows and macOS)

This guide provides you with 2 methods: a FontForge GUI-based method, or a script-based method for mass conversions of multiple fonts at once, which is a little more involved (WIP, not available yet). We will go with the GUI-based method first, since it is the simplest to understand.

Please note that both methods will still require usage of the command line to some extent.

# GUI Method

Open your font in FontForge. For this guide, I will use [JetBrains Mono Medium](https://www.jetbrains.com/lp/mono/) as an example.

After opening the font, you will be greeted with this screen:

<img width="1059" alt="Screenshot 2022-11-15 at 11 56 29" src="https://user-images.githubusercontent.com/17903236/201889232-180313df-781a-439d-834c-94596ed15c14.png">

After that, we need to set the font size that we want to generate a BDF of. To do that, click on Element->Bitmap Strikes Available:

<img width="1059" alt="Screenshot 2022-11-15 at 11 58 59" src="https://user-images.githubusercontent.com/17903236/201889795-0f2fe118-9233-4c47-94b2-f4c15418d64f.png">

After clicking on the option, you will be greeted by a pop-up window that will ask for the size of the font in pixels:

<img width="269" alt="Screenshot 2022-11-15 at 12 01 47" src="https://user-images.githubusercontent.com/17903236/201890480-3facfe6c-23e3-4ef5-8aee-d789c343894b.png">

Make sure to select "X" at the top and both "Use FreeType" and "Create Rasterized Strikes (Not empty ones)" at the bottom. After making sure that "X" is selected, set the height of the font in pixels in the "Pixel Sizes" field. For my purposes, I need a font with a maximum height of 29 pixels, so I will type "29" into the field.

After setting the pixel sizes, the 2 text fields above the "Pixel Sizes" field will fill up as well. **Do not try to change the values, as this can potentially result in your font not rendering correctly in Ucglib later on.**

Click "OK" to continue.

After clicking OK, click on File->Generate Fonts...:

<img width="1059" alt="Screenshot 2022-11-15 at 12 08 25" src="https://user-images.githubusercontent.com/17903236/201891958-f545975b-68fa-4fc4-b4de-7c2db260098f.png">

And then, a new pop-up window will show up:

<img width="392" alt="Screenshot 2022-11-15 at 12 09 40" src="https://user-images.githubusercontent.com/17903236/201892207-30b0f414-4b06-49d0-9f52-87dfa1bd7a78.png">

Go to the directory where you want to save your final file. After going to the directory, set the file name, and make sure that you select "No Outline Font" on the left dropdown menu and select "BDF" in the format dropdown menu on the right. After ensuring all settings are correct, click on "Generate". Now, one more final popup will show up, asking for the BDF's resolution.

<img width="202" alt="Screenshot 2022-11-15 at 12 16 04" src="https://user-images.githubusercontent.com/17903236/201893732-1e6e8c66-0381-4700-abe4-e3cb99f03a7d.png">

Make sure to select 75. Selecting other resolutions may result in the font not displaying properly on the display when rendered with Ucglib down the road.

After choosing 75, click "OK". The BDF generation might take a little bit, depending on your computer's speed and the amount of glyphs supported by the font. After generation is done, you will end up with a BDF file in the directory you selected earlier.

### Generating the final UCG font file from the generated BDF file

Open a command line where you put your build of my fork of bdfconv.

Now, let's construct the command:

```
$ bdfconv -b <0/1/2/3> -f <0/1/2> -m <unicode ascii mapping> -o <output file> <bdf file path>
```

#### What build mode to choose

Build mode 0: The most compact and the glyph bitmap is minimal. Glyphs stay proportional to their original height in the BDF.

Build mode 1 (common height): Like mode 0, but the glyph bitmap is extended to the height of the largest glyph in the glyphs that will be converted.

Build mode 2 (monospace/common height+width): Like Mode 1, but the glyph width is set to the largest glyph in the glyphs that will be converted.

Build mode 3 (multiple of 8): Like mode 2, but the width and height of every glyph is forced to be a multiple of 8.

#### What format to choose

For this guide, we are only going to use format 0 because only format 0 is able to convert the BDF to a format supported by Ucglib, however you have multiple choices:

Format 0: Ucglib font (supported by this library)

Format 1: u8glib font (unsupported by this library)

Format 2: u8g2 uncompressed 8x8 font (enforces `-b 3`, unsupported by this library)

#### Unicode ASCII Mapping (Not required)

This feature lets you select a specific group of characters (identified by Unicode ASCII code) out of the entire glyph library in the BDF to actually convert. This feature was built in order to conserve RAM/storage usage and for excluding glyphs that you know you will not have a need for.

Here's a few examples for a valid character map:

```
-m '32-255'     select glyphs from encoding 32 to 255
-m '32-255,~64' select glyphs from encoding 32 to 255, exclude '@'
-m '32,48-57'   select space, '1', '2', ... '9'
```

Please note that this argument is completely optional and you don't have to specify a map. By default, `bdfconv` will convert all available glyphs.

In my case, I need build mode 2 (monospace mode, because JetBrains Mono is a, well, *monospace* font, obviously), format 0 (the only one supported by this library in essence) and because I didn't need any special non-English characters, I went with a map of 32-126 (`-m '32-127'`, the right side of the range is non-inclusive). In the end, this is the final command I made:

```
bdfconv -b 2 -f 0 -m '32-127' -o ucg_font_jbmm29_mr.ufb ucg_font_jbmm29_mr.bdf
```

(.ufb is the file extension that Ucglib searches for in the SD card when setting the font)

After running the command, you will end up with a UFB file in the directory that contains `bdfconv`. Now, to install the font in a location where Ucglib can see it, copy the final UFB file to `<SD card root>/fonts/` (create the `fonts` directory if you don't have one already made).

Installation finished!

# Script-Based Method

WIP, unavailable at the moment.

# Custom Font Usage Example in Ucglib

For this example, we are going to assume that we have a UFB font file in `<SD card root>/fonts/` called `ucg_font_jbmm29_mr.ufb`.

When calling `setFont(_:)`, pass a string containing the name of the UFB file without the extension and without its path:

```swift
import SwiftIO
import UcglibSwiftIO
import MadBoard

let spi = SPI(Id.SPI0, speed: 14000000)

var ucg = Ucglib_ST7735_18x128x160_HWSPI(spi: spi, cd: Id.D5, cs: Id.D9, reset: Id.D4)

ucg.setColor(r: 255, g: 255, b: 255)

ucg.begin(isTransparent: UInt8(UCG_FONT_MODE_SOLID))
ucg.clearScreen()
ucg.setRotate180()

ucg.setFont("ucg_font_jbmm29_mr")

ucg.setColor(r: 255, g: 255, b: 255)
ucg.setColor(idx: 1, r: 0, g: 0, b: 0)
ucg.setPrintPos(x: 0, y: 24)
ucg.print("Hello")

ucg.setPrintPos(x: 0, y: 50)
ucg.print("World!")
```