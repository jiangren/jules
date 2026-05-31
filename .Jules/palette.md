## 2024-06-01 - Semantic Navigation and Keyboard Focus
**Learning:** In the games project, generic <div> elements are used for navigation menus without proper ARIA labels, and default browser focus outlines are masked or insufficient for custom CSS Module links, hampering keyboard navigation.
**Action:** Always use semantic <nav> tags with descriptive, localized aria-labels (e.g., aria-label="游戏菜单") for link collections, and explicitly add &:focus-visible styles (e.g., outline: 3px solid #0984e3; outline-offset: 2px;) to ensure keyboard accessibility.
