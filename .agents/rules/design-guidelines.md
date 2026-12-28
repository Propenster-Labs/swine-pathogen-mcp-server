---
trigger: always_on
description: UI/UX design guidelines and mandatory multi-viewport visual verification rules.
---

# Design Guidelines

## 1. Corner Radius and Shapes
1. Use different corner radii for components of different sizes (e.g., modal 16px, panel/card 12px, button/input/table frame 6px–8px, compact badge/tag 4px).
2. Adjust inner corner radii based on the outer corner radius and spacing (`innerRadius = max(2px, outerRadius - padding)`).
3. Don't make all buttons and tags pill-shaped (`rounded-full`); prefer crisp rectangular radii (`4px`–`6px`) for tags, badges, and buttons.
4. Keep the corner radius consistent for components of the same type.

## 2. Spacing and White Space
5. Prioritize the following pixel spacings: `4, 8, 12, 16, 24, 32, 48`.
6. Spacing within a group must be strictly smaller than spacing between groups.
7. Text must not sit flush against card edges.
8. Avoid large areas of pointless white space.

## 3. Alignment and Layout
9. Strictly align headings, body text, icons, and buttons.
10. Standardize icon size (`14px` / `16px`), stroke weight (`1.75`), and icon-to-text gap (`6px`–`8px`).
11. Use indentation to distinguish hierarchy/menu levels.
12. Don't make all content into cards of the same size; break cookie-cutter symmetrical grids with intentional hierarchy.

## 4. Typography and Information Hierarchy
13. Every section needs a clear visual focal point.
14. Avoid bolding all text at once; reserve bold/semibold for headings and focal numbers.
15. Secondary text should be de-emphasized but still clearly readable (accessible contrast).
16. Highlight key numbers and align numbers consistently (`tabular-nums`, right-aligned numeric table columns).

## 5. Color and Decoration
17. Don't default to blue-purple gradients and glow effects.
18. Don't give every icon a colored background.
19. Reduce nested cards and redundant borders; rely on whitespace, alignment, and subtle dividers instead of boxes inside boxes.
20. Keep shadows soft and natural; avoid heavy shadows.
21. Don't rely on color alone to distinguish different states; pair color with iconography, markers, or clear labels.

## 6. Product Identity
22. Avoid cookie-cutter homepage design templates.
23. Choose a design style based on the product's purpose (scientific surveillance ledger for genomics/epidemiology).
24. Use real content; never make up data or features.
25. Keep the brand, typography, and interaction style consistent.

## 7. Mandatory Visual Verification Before Delivery
- Before delivering UI work, open the live app in a real browser and capture actual screenshots on **desktop** (`1440x900`), **tablet** (`768x1024`), and **phone** (`390x844`).
- Inspect every screenshot for corner radius, spacing, alignment, visual focal points, decoration, information density, color, multi-screen adaptation, and product identity.
- Fix any issues found and capture fresh screenshots to verify the fixes. Never rely on code inspection alone.
