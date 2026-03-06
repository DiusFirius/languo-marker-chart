# Color approximator

## Purpose
Tool is designed to ease burden of looking for appropriate color for coloring book pictures

## Flow
1. User presses button on UI
2. User points camera on the color in coloring book
3. User presses button to capture color
4. System scans color, finds HEX code and compares (or approximates) it to database
5. System shows colors that are best suited for specific color

## Ways to approximate color

### Euclidean Distance in RGB

- Compute distance: `distance = sqrt((r1-r2)² + (g1-g2)² + (b1-b2)²)`
- Simplest approach
- Pros: Fast, easy to implement.
- Cons: RGB is non-uniform - equal distances don't look equally different to humans

### Delta E in CIE Lab

Convert both colors to CIE L*a*b* color space first, then compute distance. Lab is designed to match human perception

- Formulas: ΔE76 (basic), ΔE94, ΔE2000 (most accurate).
- Convert RGB → XYZ → Lab, then compute ΔE
- Pros: Best perceptual accuracy
- Cons: More complex conversion math, but still doable in JS. Maybe use a library?

### Euclidean Distance in HSL/HSV

- Convert to HSL/HSV and weight hue more heavily than saturation/lightness
- Pros: Better than raw RGB for hue-based mathching
- Cons: Hue is circular (0=360), needs special handling

### Weighted RGB

Like RGB distance but with perceptual weights:
```distance = sqrt(0.299*(r1-r2)² + 0.587*(g1-g2)² + 0.114*(b1-b2)²)```
Pros: Simple, better than plain RGB, no conversion needed.
Cons: Less accurate than Lab.