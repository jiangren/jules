## 2024-06-02 - Home Menu Accessibility Improvements
**Learning:** Default `div` wrappers for links obscure navigation structure for screen readers. Additionally, browser default focus outlines are frequently insufficient or hidden on custom styled links using CSS modules.
**Action:** Use semantic `<nav>` elements with `aria-label`s for grouping links. Always explicitly define `&:focus-visible` styles with high contrast outlines on custom buttons and links.
