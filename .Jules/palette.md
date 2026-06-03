## 2026-06-03 - Semantic Navigation and Focus Styles
**Learning:** Menu links without semantic `<nav>` wrappers and explicit `:focus-visible` outlines break screen reader expectations and keyboard accessibility.
**Action:** Always wrap menu link collections in `<nav aria-label="...">` and apply explicit `&:focus-visible` styles.
