
## 2026-05-26 - Navigation Semantics and Focus Visibility
**Learning:** In the games project, `div` containers are frequently used for navigation menus instead of semantic `<nav>` elements, and custom styled buttons/links often lack explicit `:focus-visible` styles, which degrades keyboard and screen reader accessibility.
**Action:** Ensure all navigation link collections are wrapped in `<nav>` with appropriate `aria-label`s (in Chinese) and add explicit `&:focus-visible` outlines to custom buttons and links.
