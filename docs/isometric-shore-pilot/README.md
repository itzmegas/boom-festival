# Southwest shore visual pilot

**Recommendation: adjust before expanding.** Keep the planted bank in this sector: it separates the pale trail from the shallow water at close zoom on both screen sizes. It is barely visible in the desktop overview and entirely hidden behind markers in the mobile overview. More tiny detail will not fix that; check the treatment on a phone before deciding whether it is worth repeating.

## Comparisons

Before is on the left, after on the right. The baseline is the local `feat/geographic-map` working tree at `d3ffd86`, including its existing, uncommitted shore accents and low tree crowns. The candidate adds only a planted band to the shared SVG, between the existing trees near Dance Temple and the trail junction toward Camping.

| View | Result |
| --- | --- |
| [Desktop overview](desktop-overview.webp) | The trail and shore remain readable; the green strip is subtle with markers visible. |
| [Desktop close-up](desktop-close.webp) | The green bank separates the continuous cream trail from turquoise shallows. It tapers into the tree bases and under the trail and lake edges without a visible tile seam. |
| [Mobile overview](mobile-overview.webp) | With default markers visible, the before and after captures are pixel-identical. |
| [Mobile close-up](mobile-close.webp) | The green band still reads as a separate surface; fine grass strokes are secondary. The trees retain their existing scale and silhouette. |
| [SVG fallback](svg-fallback.webp) | The same separation reads without WebGL. The existing schematic paths, labels, and landmarks are intact. |

## Art direction

- **Palette:** muted sage `#a5b584`, darker olive `#879a69`, soft grass accents `#c9cf9f`; keep the existing cream trail and turquoise shallows.
- **Scale and silhouette:** one low, tapering crescent beneath the existing broad crowns. No new trees, raised objects, or changes to the trail width or shore geometry.
- **Light:** keep the warm directional light and contact shadows. Matte ground colors sit under the shadows without adding another lighting cue.

## Verification

Chromium 151.0.7922.34: desktop 1440 × 1000 and Pixel 7 emulation at 390 × 844. Each before/after pair matched canvas dimensions, camera target, yaw, pitch, and distance exactly. Overview used defaults with markers visible; close-ups used the built-in marker toggle, the 35% distance limit, and a pan to the same point. The serialized POI list, including coordinates, matched exactly.

- `npm test`: 45 passed. `npm run build`: 50 pages built, 0 errors, warnings, or hints.
- `npm run test:e2e -- --workers=2`: 58 passed, including marker selection, desktop and touch rotation, pan/pinch/reset, WebGL and SVG fallback, and the unchanged geographic view. The new color-separation test failed on the baseline and passed on the candidate.
- The shared plan grew by 577 bytes uncompressed. The comparison images are documentation only and are not shipped with the site.
- No physical phone or device GPU performance was tested.
