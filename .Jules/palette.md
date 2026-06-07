## 2024-05-24 - Navigation and Focus Styles in Games Project
**Learning:** Custom CSS modules in the games project mask default browser focus outlines. Relying on generic div wrappers for navigation menus hinders screen reader accessibility. Chinese labels like aria-label="游戏菜单" are required for localized screen readers.
**Action:** Always wrap collections of navigation links in a <nav> with a localized aria-label and include explicit &:focus-visible styles (e.g., high-contrast outlines) for custom buttons and links.
