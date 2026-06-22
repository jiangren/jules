
## 2026-06-22 - Semantic Navigation for Game Menu
**Learning:** Using generic `<div>` wrappers for collections of navigation links impairs screen reader accessibility. Replacing them with semantic `<nav>` elements and localized `aria-label`s significantly improves navigation context without requiring custom CSS.
**Action:** Always use `<nav>` with `aria-label` (matching the platform's primary language) for menus and link collections instead of generic containers.
