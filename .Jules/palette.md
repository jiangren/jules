
## 2024-06-27 - Use semantic nav for menus
**Learning:** Menus and collections of navigation links should be wrapped in semantic `<nav>` tags with appropriate Chinese `aria-label`s instead of generic `<div>` wrappers to ensure proper screen reader accessibility.
**Action:** Always check if a list of links functions as a primary or secondary menu and use `<nav>` with descriptive `aria-label` (e.g., `aria-label="游戏菜单"`).
