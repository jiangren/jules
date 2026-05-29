## 2024-05-29 - Semantic Navigation and Focus States
**Learning:** The games project requires navigation menus to be wrapped in semantic <nav> tags with localized aria-label="游戏菜单", and custom CSS Module buttons need explicit &:focus-visible outlines because default browser focus rings may be overridden or insufficient.
**Action:** Always use semantic HTML tags with Chinese ARIA labels for menus and include high-contrast &:focus-visible states in LESS files for interactive elements.
