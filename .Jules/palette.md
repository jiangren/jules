
## 2024-06-09 - Semantic Navigation and Landmarks
**Learning:** The H5 games platform relies on generic `div` containers for its core menu links, which impairs screen reader navigation and lacks semantic meaning.
**Action:** Always use `<main>` for the primary content container and `<nav aria-label="游戏菜单">` equipped with appropriate Chinese `aria-label`s for collections of navigation links instead of generic `<div>` wrappers to ensure proper screen reader accessibility.
