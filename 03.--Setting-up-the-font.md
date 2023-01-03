# Extracting and importing the font

Our font is in the executable file, in this case SLPS_017.97 . It is located at 0x98578 ( 632 992 ) and it's 0x5D00 ( 23 808 ) bytes long. The vanilla font, howewer, lacks a lot of character so needs to be edited. Instead, i'd recommend extracting the one from the spanish translation patch, it contains all uppercase and lowercase letter of the alphabet, and makes it easier to read the encoded text.

To do this we'll use DW-Font editor. We open up the app and click on the extract font button and select our executable file.

[image of extracting font]

Then the tool will show a list of characters and their 2-byte value. There are close to 1000 Characters, so don't be alarmed, later you'll find out why that's actually wonderful.

[image of open font]

Next, we'll save our extracted font to a file for safekeeping and sorting purposes. It's actually wiser to edit the files, and only reimport the font for testing. The .1bppf is a made-up extensions for this tool, it's just a binary file containing the font as-is.

[image of saving file]

To open a font file, just click open font file.

[image of opening file]

# Editing the font

Characters are glyphs, we'll use that name from now on. To edit any glyph you need to click it on the glyph list:

[image of open glyph]

The glyph will open up in full pixel glory. As the font is monochrome (and colors are drawing changes for test) there's only two option for every pixel, black squares won't draw, white squares will draw. You can click any square to alternate it's state.

[image of black square clicked]

Due to the edits in character width for the spanish translation, if you are keeping the 8 pixel wide characters, the last 4 columns will only display if that glyph is the last character to be printed in a text. Keep this in mind when making your glyphs.

To save your changes to that glyph, click on save glyph. You'll notice and asterisk (*) is added to the glyph entry in the glyph list.

[image of edited glyph]

This will mean that glyph was edited, and how many times. Howewer, this doesn't save the font file.

Once you are done with your changes, click the save font file to save your work.

# Time to glyph things up

When editing any executable text you'll find out soon that space is way limited. So we should make special characters that combined can display a longer text in fewer characters. How convenient to have over 900 glyphs to work with!

[image of a glyph containing multitext]

So whenever we edit a glyph, the actual character that will be read by the font will be displayed in this box. So it can be properly documented wich string of kanji means COMPLETE! by copying & pasting the characters in any kind of table.

[image if characters in table]
