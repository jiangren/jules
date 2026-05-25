
## 2024-05-25 - Semantic Navigation and Keyboard Focus
**Learning:** Custom CSS Modules for navigation links can lack inherent focus styles. Grouping links in a semantic `<nav>` with an `aria-label` provides crucial context for screen readers.
**Action:** Always wrap groups of navigation links in a `<nav>` with an `aria-label` and explicitly define `&:focus-visible` styles to guarantee keyboard and screen reader accessibility.
