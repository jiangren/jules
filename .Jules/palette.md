
## 2024-05-20 - Semantic Navigation for Game Menu
**Learning:** In the `games` project, the main menu consists of a collection of links. Using a generic `<div>` wrapper hinders screen reader users from easily identifying and skipping to the navigation block.
**Action:** Replace `<div>` wrappers around main navigation link collections with semantic `<nav>` elements, and ensure they have localized `aria-label`s (e.g., `aria-label="游戏菜单"`) for Chinese-speaking users.
