## 2024-05-22 - Semantic Navigation and Focus Styles
**Learning:** The home page uses generic `<div>` wrappers for a menu of links and lacks explicit keyboard focus styles, which impairs screen reader usability and keyboard navigation.
**Action:** Use semantic `<nav>` elements with `aria-label` for collections of navigation links. Always define explicit `&:focus-visible` outlines for interactive elements to ensure clear keyboard navigability.
