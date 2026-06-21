
## 2024-06-21 - Semantic Nav for Navigation Menus
**Learning:** Using generic `<div>` wrappers for collections of navigation links impairs screen reader accessibility. Utilizing semantic `<nav>` tags with appropriate, localized `aria-label`s (like "游戏菜单" in Chinese) ensures proper navigation landmarks.
**Action:** Always replace generic menu `<div>` containers with semantic `<nav>` elements and provide context-appropriate, localized `aria-label`s.
