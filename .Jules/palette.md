
## 2026-06-01 - Semantic Navigation and Focus Styles in Games Project
**Learning:** In the games project, collections of navigation links are sometimes wrapped in generic `<div>` tags which hinders screen reader accessibility. Additionally, custom CSS module buttons without explicit `&:focus-visible` styles can fail to show clear keyboard focus.
**Action:** Always use semantic `<nav>` tags with appropriate Chinese `aria-label`s (e.g., `aria-label="游戏菜单"`) for link collections, and include explicit high-contrast `&:focus-visible` outlines (e.g., `outline: 3px solid #0984e3;`) in `.less` files for interactive elements.
