## 2026-06-26 - Semantic Navigation for Game Menus
**Learning:** Using semantic `<nav>` tags equipped with appropriate `aria-label`s instead of generic `<div>` wrappers for collections of navigation links ensures proper screen reader accessibility. User-facing UI elements and accessibility attributes (such as `aria-label="游戏菜单"`) should be written in Chinese to match the platform's primary language.
**Action:** Always use `<nav>` with a localized `aria-label` for main menus instead of generic divs.
