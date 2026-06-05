## 2026-06-05 - Semantic Nav and Focus Styles
**Learning:** Using a generic `<div>` wrapper for a collection of links misses an opportunity to provide context for screen reader users. Additionally, relying on default browser focus outlines for custom-styled buttons/links can lead to poor visibility for keyboard navigation.
**Action:** Always use semantic `<nav>` tags with appropriate `aria-label` attributes (in the app's primary language) for navigation collections, and explicitly define `&:focus-visible` styles (e.g., high-contrast outlines) in CSS modules to ensure keyboard accessibility.
