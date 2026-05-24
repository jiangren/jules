## 2024-05-24 - Add semantic navigation and keyboard focus styles
**Learning:** Generic `<div>` wrappers for navigation links prevent screen readers from properly identifying menus. Also, default browser focus rings on custom styled links are often insufficient or masked.
**Action:** Use semantic `<nav>` elements with descriptive Chinese `aria-label`s for link collections, and always include explicit `&:focus-visible` states for keyboard accessibility.
