In this topic, **Color scheme** means a set of dynamic colors which can be selected through WordPress' admin panel.

## Contents
* [Color selection policy](#color-selection-policy)
  * [Sub-colors](#sub-colors)
  * [Number of options](#number-of-options)
  * [Default color](#default-color)
* [Related codes](#related-codes)

## Color selection policy
In this section you will learn about limitation.

### Sub-colors
Every color in the color scheme is made of three colors:
* **Dark:** This is the most visible color since it covers header and footer.
* **Light:** This is often used to create a significant contrast with dark sub-color. This color should be very close to absolute white.
* **Mid:** This is something between dark and light. It is the least used color in the theme.
All three of these colors should be from one color family.

### Number of options
We need to set a limitation for maximum number of colors used in color scheme. (Because It might be difficult for the end-user to choose from a large number of colors.) For now **12** would be a reasonable number. By the way you can replace the new color with a less proper one.

### Default color
**Blue grey** is the default color of Neveshtan. As much as possible it should remain untouched since it has become an inseparable part of the theme's identity.

## Related codes
There are two blocks of code for managing the color scheme. Colors are located in `inc/customizer.php` and sub-colors are in `header.php` both beginning with the following comment: `// Color Scheme`

Start commit messages with: `ColorScheme`