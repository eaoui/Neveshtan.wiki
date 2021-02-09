_**Contributor Level:** Intermediate_

This is the reference page for contributors who are willing to make changes to color scheme. Color scheme is dynamic colors of the theme which can be chosen by admin.

## Contents
* [Color selection policy](#color-selection-policy)
  * [Sub-colors](#sub-colors)
  * [Number of options](#number-of-options)
  * [Default color](#default-color)
* [Related codes](#related-codes)

## Color selection policy
You may wish to add or replace colors in the color scheme. By reading this section you will learn more about limitations and how to select proper colors.

### Sub-colors
Every color in the color scheme is made of three colors:
* **Dark:** This is the most visible color since it covers header and footer.
* **Light:** This color is often used to create a significant contrast with dark sub-color. It is very close to absolute white.
* **Mid:** This is something between dark and light. It is the least used color in theme.
All three of these colors should be chosen from one color family.

### Number of options
It might be difficult for the end-user to choose from a large number of colors. So we need to set a limitation for maximum number of colors used for color scheme. For now **12** would be reasonable. In case you needed to add a new color while reached the maximum amount, replace it with a less proper color.

### Default color
Neveshtan is designed to be a simple and minimal yet modern blog theme; Therefor **blue grey** color was chosen as the default color. As much as possible it should remain untouched since it has become an inseparable part of the theme's identity.

## Related codes
There are two blocks of code for managing the color scheme. One is for colors and the other is for sub-colors. At the beginning of both blocks you can see the comment: `// Color Scheme`

commit message: `Color added ColorName`