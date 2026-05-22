## 2024-05-22 - Menu Semantic Navigation and Focus Styles
**Learning:** In the games project, navigation links grouped in a div lack semantic meaning for screen readers, and custom CSS Modules buttons lack explicit &:focus-visible styles, hindering keyboard accessibility.
**Action:** Always wrap grouped navigation links in semantic <nav aria-label='游戏菜单'> tags and explicitly define &:focus-visible with high-contrast outlines for all custom links and buttons.
