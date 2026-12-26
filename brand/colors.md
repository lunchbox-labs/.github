# Colors

The official color of Lunchbox Labs is pink **`#F78AEE`**. These are the colors the org site uses, and the ones to use anywhere else the org needs some.

| Role | Light | Dark |
| --- | --- | --- |
| Page background | `#FFF8FE` | `#18111A` |
| Surface | `#FFFFFF` | `#241A26` |
| Body text | `#281423` | `#FFF5FD` |
| Link text | `#992B91` | `#F78AEE` |
| Button fill | `#F78AEE` | `#F78AEE` |
| Button label | `#281423` | `#281423` |
| Control border | `#992B91` | `#F78AEE` |
| Card border | `#ECD5E8` | `#3D2C40` |
| Focus outline | `#281423` | `#FFF5FD` |

- Use pink for accents and the main action on a page. It fills a large area only where that area is the subject, like the lunchbox on the site.
- Pink isn't readable as text on light: it has 2.05:1 contrast on the page background and 2.14:1 on white. Use the darker pink for links there, and underline links in prose.
- Keep button labels dark in both themes. White on pink is also only 2.14:1.
- In the light theme, give pink buttons a darker pink border, because the fill alone barely stands out from the page.
- Make focus outlines 3px wide with a 3px offset. In the dark theme the pale outline has only 2.01:1 contrast against pink, so the dark gap between them has to stay visible.
- The card border is decoration. Anything that needs a visible edge, such as a field, uses the control border.
- Pink doesn't mean success, error or selected. Say those with words or an icon.
- Text needs 4.5:1 contrast, and control borders and focus outlines need 3:1. The colors above meet that on the page background and surface; check any new pair, including hover states, in both themes.

Type, spacing and layout are whatever the site's theme does by default. Keep it flat, with no gradients or glass effects, and use [Lucide](https://lucide.dev) icons instead of emoji.
