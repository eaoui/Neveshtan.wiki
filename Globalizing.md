_**Difficulty Level:** Easy_

One of our goals is to make Neveshtan available for as many language as possible. Thereby every commit about it will be welcomed.

This page is divided into two different topics related to globalization: localizing and developing for right-to-left languages

## Contents
* [Localizing](#localizing)
  * [Improving an existing translation](#improving-an-existing-translation)
  * [Adding a new translation](#adding-a-new-translation)
* [Developing for RTL languages](#developing-for-rtl-languages)

## Localizing

This section provides an instruction for making theme available for an specific language.

To begin, firstly you should be familiar with the targeted language and English which is the source language. (Alternatively, you can use another existing translation as your source; but make sure to use translation files containing valid and accurate translations). Secondly you should translate some terms considering their usage inside the theme.

In the following, we assume you are using **Poedit** as your translation tool.

### Adding a new translation
1. Open Poedit.
2. Open "Create New Translation".
3. In the new window choose "PO Translation Files".
4. Then Go to `languages` inside the theme directory and choose one of translations listed.
5. In the new window choose the desired language from drop-down menu and hit "OK".
6. enjoy translating...
8. Save it in `languages` directory.
7. Stage and commit the changes with following message: `Translation added language_REGION`

### Improving an existing translation
1. Go to `languages` directory. There you will see translation files listed in `.po` and `.mo` formats.
2. Look for your desired translation filed named as `language_REGION.po` (for instance `fa_IR.po`). If it's not there, you can use [add a new translation](#add-a-new-translation).
3. Open the file and enjoy translating...
4. Save it.
5. Stage and commit the changes with following message: `Translation changed language_REGION`

## Developing for RTL languages

Some languages' typeface is written from right to left. Therefor most of the elements inside the theme's style-sheet need to be directed to right-to-left format. WordPress has an appropriate method which lets theme-developers add a separate style-sheet to append necessary selectors and properties.

`rtl.css` located in the theme's main directory is the file you are going to deal with.

Here is a _incomplete_ list of **CSS properties** you need to checkout in `style.css`:
* direction
* float
* margin
* padding
* margin-*
* padding-*
* right
* left
* transform
* border
* border-*
* text-align

You should test the result after each modification. [RTL Tester](https://wordpress.org/plugins/rtl-tester/) plugin is recommended for this purpose.

Stage and commit the changes with message: `RTL changed`