## 2024-05-24 - Keyboard Navigation and Semantic Menus
**Learning:** The default browser outlines for link buttons are masked or insufficient when using custom gradient backgrounds and shadow hover effects in the games project. Additionally, grouping navigation links in a generic `<div>` hides the menu structure from screen readers.
**Action:** Always use `<nav aria-label="游戏菜单">` for game menus and include explicit `&:focus-visible` styles (e.g., `outline: 3px solid #0984e3; outline-offset: 2px;`) for custom buttons.
