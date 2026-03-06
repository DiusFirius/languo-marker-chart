# Claude Code Assistant Notes

This file contains notes and context for Claude Code assistant sessions working on the Languo Marker Chart project.

## Project Overview
Interactive web application for browsing and searching Languo 240 acrylic marker colors. Hosted on GitHub Pages as a static site.

## Current State (2026-03-06)
Core app is complete and merged to main. Current branch: `feature/color-approximator`.

### Implemented Features
- 20×12 marker grid with exact physical chart positions (array index 0-239)
- Partial matching search with simultaneous blinking animation for all results
- Animation continues until search is cleared
- Automatic text contrast (black/white based on luminance)

### File Structure
```
index.html          - Main page with search input and marker grid
css/styles.css      - All styles
js/markers-data.js  - Color data array (240 markers)
js/app.js           - Grid rendering, search, animation logic
doc/                - Feature documentation
```

## Technology Stack
- Pure HTML5/CSS3/Vanilla JavaScript (ES6+)
- No frameworks or build process
- GitHub Pages deployment

## Development Approach
- Work must be done in separate branches (not main)
- Do not commit changes on your own
- Lints should pass
- Based on done work, output commit message based on made changes

## Critical Requirements
1. **Exact 20×12 grid layout** on ALL devices (never reorganize)
2. **Markers in exact physical chart positions** (via array index 0-239)
3. **Partial matching search** (mandatory)
4. **Multiple results blink simultaneously**
5. **Animation continues until search cleared**
6. **Automatic text contrast** (black/white based on luminance)

## Next Feature: Color Approximator
**Branch:** `feature/color-approximator`
**Doc:** `doc/color-approximator.md`

### Purpose
Let users point their camera at a color in a coloring book, capture it, and find the closest matching Languo markers.

### Flow
1. User presses button on UI
2. User points camera at a color in coloring book
3. User presses button to capture color
4. System scans color, finds HEX code and compares/approximates it to the marker database
5. System shows markers best suited for that color

### Color Matching Approaches (ranked by accuracy)
1. **Delta E in CIE Lab** (recommended) - Convert RGB → XYZ → Lab, compute ΔE2000. Best perceptual accuracy, matches human vision. More math but doable in vanilla JS.
2. **Weighted RGB** - `sqrt(0.299*(r1-r2)² + 0.587*(g1-g2)² + 0.114*(b1-b2)²)`. Simple, better than plain RGB, no conversion needed.
3. **Euclidean RGB** - `sqrt((r1-r2)² + (g1-g2)² + (b1-b2)²)`. Simplest but least perceptually accurate.
4. **HSL/HSV distance** - Better hue matching but hue is circular (0=360°), needs special handling.

### Implementation Notes
- Camera access via `getUserMedia` API
- Color capture from canvas pixel sampling
- Results should highlight matching markers in the existing grid (reuse blink/highlight mechanism)
- Consider whether to use a library for Lab conversion or implement from scratch

---
*Last updated: 2026-03-06*
