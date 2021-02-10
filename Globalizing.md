## Contents
* [Localizing](#localizing)
  * [Improving an existing translation](#improving-an-existing-translation)
  * [Adding a new translation](#adding-a-new-translation)
* [Maintaining translatability](#maintaining-translatability)
* [Developing RTL style](#developing-rtl-style)

## Localizing

This section provides a beginner-friendly manual for string (displayed text) translators. In the following, we assume you are using **Poedit** as your translation tool.

### Adding a new translation
1. Open Poedit.
2. Hit "Create New Translation".
3. In the new window choose "PO Translation Files", then locate `languages` inside the theme's directory and choose any of translations listed.
4. In the new window choose the desired language from drop-down menu and hit "OK".
5. enjoy translating ...
6. Save it in the `languages` directory.
7. Stage and commit the changes with a message staring with: `Translation add`

### Improving an existing translation
1. Go to `languages` directory. There you will see the translation files.
2. Look for your desired translation's PO file with the following name format: `language_REGION.po` _not found? you can [add a new translation](#add-a-new-translation)._
3. Open the file and enjoy translating ...
4. Save it.
5. Stage and commit the changes with a message staring with: `Translation modify`

## Maintaining translatability

While dealing with strings, following these rules is vital to keep the theme translatable:

* Use `__('Some string', 'neveshtan')` instead of `'Some string'`
* Use `_e('Some string', 'neveshtan')` instead of `echo 'Some string'`

## Developing RTL style

**What is it?** Some languages' typeface is written from right to left. Therefor most of the elements inside the theme's style-sheet need to be directed to right-to-left layout. WordPress has an appropriate method which lets theme-developers add a separate style-sheet to append only necessary selectors and properties.

`rtl.css` located in the theme's main directory is the file needs to be modified. It's recommended to check the result after each modification. [RTL Tester](https://wordpress.org/plugins/rtl-tester/) plugin is recommended for this purpose.

Start commit messages with: `RTL modify`