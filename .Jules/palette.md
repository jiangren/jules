
## 2024-05-24 - Add semantic navigation and keyboard focus styles
**Learning:** When styling custom buttons or links in the games project using CSS Modules, default browser outlines can be insufficient or masked. Furthermore, collections of navigation links should use semantic `<nav>` elements with Chinese `aria-label`s (e.g., `aria-label="游戏菜单"`) for screen readers.
**Action:** Always include explicit `&:focus-visible` styles with high-contrast outlines for custom links/buttons and use semantic `<nav>` elements with proper `aria-label`s for menus.
