# Feature: Hover Underline Animations

## Description
This submission introduces two new hover effects commonly used in modern web design for navigation links and inline text buttons:

1. `.ease-hover-underline-grow` - Underline draws in from left to right on hover.
2. `.ease-hover-underline-center` - Underline draws outwards from the center on hover.

Both effects are implemented using highly performant CSS `transform: scaleX()` on the `::after` pseudo-element, ensuring smooth 60fps animations without triggering layout repaints.

## Implementation Details
- Uses `currentColor` to automatically match the text color of the parent element.
- Exposes standard EaseMotion naming conventions (`ease-hover-*`).

## Files
- `style.css` - The CSS definitions for the new hover effects.
- `demo.html` - A navigation bar demonstration.
