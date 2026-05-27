
## 2024-05-27 - Semantic Navigation and Focus Styles in Games Project
**Learning:** Default browser focus outlines are often insufficient or masked in CSS modules, and generic <div> wrappers for menus lack screen reader context in the games project.
**Action:** Always use semantic <nav aria-label="游戏菜单"> for link collections and explicitly add &:focus-visible styles with high-contrast outlines to custom links to ensure keyboard accessibility.
