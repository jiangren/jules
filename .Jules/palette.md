
## 2024-06-20 - Semantic Navigation Menus
**Learning:** The H5 game platform relies heavily on a central home page serving as a directory of game links, originally implemented as a generic `<div>`. Screen readers treat this as standard content rather than a navigational hub.
**Action:** When designing menus or collections of navigation links in web projects, use semantic HTML tags like `<nav>` equipped with appropriate `aria-label`s (in Chinese to match the platform, e.g., `aria-label="游戏菜单"`) to ensure proper screen reader accessibility.
