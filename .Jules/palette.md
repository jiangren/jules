
## 2024-05-31 - Semantic Navigation and Focus Styles
**Learning:** The games platform's custom buttons and links lack explicit `:focus-visible` styles, and the main menu wrapper uses a generic `<div>`, hindering keyboard and screen reader accessibility.
**Action:** Always wrap collections of navigation links in semantic `<nav>` elements with descriptive `aria-label`s, and include explicit `:focus-visible` outlines on all custom interactive elements.
