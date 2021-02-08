This is the reference page for contributors who are willing to add a new font to theme. Modifying styles related to font will be added later.

# Contents
* [Adding a new font](#adding-a-new-font)
  * [1. Select a proper web-font](#1-select-a-proper-web-font)
  * [2. Choose 2 Styles](#2-choose-2-styles)
  * [3. Prepare 4 file formats for each style](#3-prepare-4-file-formats-for-each-style)
  * [4. Control the name for each 8 file](#4-control-the-name-for-each-8-file)
  * [5. Copy the files to fonts directory](#5-copy-the-files-to-fonts-directory)
  * [6. Edit Customizer.php file](#6-edit-customizerphp-file)
  * [7. Stage and commit the change](#7-stage-and-commit-the-change)

# Adding a new font

These are the steps you need to take for adding a new font to theme. You can also use this for replacing the existing font.

## 1. Select a proper web-font
What is a proper web-font? It is a font which is:
* Free
* Readable
* Standard
* Designed for web
* Tested
* Popular
* Downloaded from a reliable source

## 2. Choose 2 Styles
To avoid some extra kilobytes of download for blog visitors, only normal and bold font-weights are being used; so for each weight you must choose one style among the specified set of styles:
* For normal: From light (300) to semi-bold (600)
* For bold: From semi-bold (600) to black (900)

Thin and extra-light is excluded due to readability concerns.

## 3. Prepare 4 file formats for each style
To support a wide rage of web browsers, all the file formats listed below must be included:
* EOT
* WOFF2
* WOFF
* TTF

In case the font pack was not containing any of these formats, use a proper generator. Be aware to choose fonts which their license includes "modification permission".

## 4. Control the name for each 8 file
You have 4 files for each weight. Make sure that all files are named in the following format:
* for normal:`FontName`
* for bold: `FontName-Bold`

Replace _FontName_ with the font's name in PascalCase format (for instance TitilliumWeb and Sahel).

We are using a fixed name format, because files will be dynamically attached to the CSS @font-face by PHP variables. Besides, by this practice we are attempting to keep files tidy as possible.

## 5. Copy the files to fonts directory
Here is the path to fonts directory: `assets/fonts`

## 6. Edit Customizer.php file
1. Go to `inc/customizer.php`
2. Locate `// Fonts` section
3. Look for the related language/typeface in the comments (for example `// Latin`) if none of them was proper for the font, add a new one
4. Add font's "[file name for normal](#4-control-the-name-for-each-of-8-files)" and "display name" under the proper language/typeface. The new line would be like: `'FontName' => 'Font Name',`

## 7. Stage and commit the change
Commit message: `added new font: Font Name`