## 2024-06-25 - Semantic Navigation in Menus
**Learning:** Menu collections consisting purely of links need semantic HTML boundaries (`<nav>`) and localized aria-labels (e.g. `aria-label="游戏菜单"`) for screen readers to announce them properly as a distinct navigation region in the H5 game center.
**Action:** Whenever a collection of game links is presented, use a `<nav>` tag equipped with an appropriate Chinese `aria-label` instead of a generic `<div>` wrapper.
