
## 2024-06-28 - Semantic Navigation in React Apps
**Learning:** In the `games` project, lists of route Links were wrapped in generic `<div>`s instead of semantic `<nav>` elements, which hinders screen reader users from identifying the primary navigation landmark. Also, accessibility attributes like `aria-label` need to be localized (e.g., "游戏菜单") to match the Chinese UI.
**Action:** Always use `<nav aria-label="...">` instead of `<div className="menu">` for routing collections to ensure semantic landmark navigation for screen readers.
