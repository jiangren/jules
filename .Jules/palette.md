
## 2024-10-24 - Semantic Navigation and Focus Styles
**Learning:** In the games project, custom links built with CSS Modules and generic container wrappers lack semantic meaning for screen readers and miss default focus outlines, hindering keyboard navigation.
**Action:** Always wrap link collections in a `<nav aria-label="游戏菜单">` and add explicit `&:focus-visible` styles to interactive components.
