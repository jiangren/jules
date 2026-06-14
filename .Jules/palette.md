## 2024-10-24 - Semantic Navigation in Hub
**Learning:** The games project main hub uses generic div containers for its primary link collections, which reduces discoverability for screen reader users on this platform.
**Action:** Always wrap primary game link collections in a semantic `<nav>` tag and provide localized Chinese aria-labels (e.g., `aria-label="游戏菜单"`) to ensure accessible navigation.
