## 2024-06-05 - Semantic Navigation & Focus Indicators
**Learning:** Custom styled components (like `.linkButton`) lose default browser focus outlines when styles override them or rely heavily on background changes. Wrapping links in a generic `<div>` hides the site structure from screen readers.
**Action:** Always use semantic `<nav>` with descriptive `aria-label` (in Chinese, matching platform language) for menus, and explicitly declare `&:focus-visible` with high-contrast outlines for all custom links and buttons.
