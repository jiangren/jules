
## 2024-06-08 - Semantic Navigation for Game Menus
**Learning:** The games project relies heavily on `<div>` wrappers for collections of navigation links (like the main game menu), which creates an accessibility barrier for screen reader users trying to navigate the H5 game center.
**Action:** Replace generic `<div>` wrappers around `<Link>` collections with semantic `<nav>` elements equipped with localized `aria-label` attributes (e.g., `aria-label="游戏菜单"`) to establish accessible landmark regions.
