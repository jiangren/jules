## 2024-06-16 - Semantic Navigation Landmarks
**Learning:** Using generic div containers for primary game menus prevents screen readers from identifying the main navigation list. Adding a semantic `<nav>` tag with a localized Chinese ARIA label helps users relying on assistive tech navigate the platform more effectively.
**Action:** Always use `<nav aria-label="导航名称">` instead of `<div>` wrappers for collections of primary navigation links in the platform.
