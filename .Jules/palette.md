
## 2024-06-25 - Use semantic tags for game menus
**Learning:** In H5 web projects like `games`, screen readers benefit greatly from semantic HTML like `<nav>` equipped with appropriate `aria-label`s (in Chinese to match the platform) instead of generic `<div>` wrappers.
**Action:** Always replace generic `<div>` wrappers around navigation links with `<nav aria-label="游戏菜单">` to ensure proper screen reader accessibility.
