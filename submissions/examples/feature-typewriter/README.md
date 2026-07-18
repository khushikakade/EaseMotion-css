# Feature: Typewriter Text Effect

## Description
This submission introduces a classic "Typewriter" text animation (`.ease-typewriter`). It is a highly requested and popular visual effect, particularly for hero sections, terminal/code-like UI elements, and portfolios.

## Implementation Details
- Uses CSS `width` animation with `steps()` timing function to simulate character-by-character typing.
- Includes a blinking caret cursor (`border-right`) animated using `step-end`.
- Exposes standard EaseMotion naming conventions (`.ease-typewriter`).

## Files
- `style.css` - The CSS definitions for the new effect.
- `demo.html` - A visual demonstration of the typing effect.
