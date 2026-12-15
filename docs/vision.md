# Boom Festival: an explorable portrait of Boomland

Build a geographically coherent isometric diorama of Boom Festival. Someone
who has been there should recognize the grounds with the labels hidden.
Someone who has never been should want to zoom in and explore.

The guiding distinction is between **Boomland**, the physical place, and
**Boom Festival**, the creative interpretation that brings it to life.
Keep the place recognizable and let the artwork change.

## What stays faithful and what can change

| Layer | Preserve | Creative freedom |
| --- | --- | --- |
| Geography | Shoreline, orientation, paths, relative distances and the positions of stages and campsites | Simplify contours for readability without changing how places connect. |
| Architecture | Footprints, relative scale and recognizable silhouettes | Emphasize height or distinctive shapes so landmarks read at a distance. |
| Art | A clear overview and details worth discovering up close | Explore color, light, textures, planting, patterns and small illustrated scenes. |

For example, keep Dance Temple in the right relationship to the lake and
nearby paths. Its canopy can stand a little taller to help people spot it.
Its ornamentation can be entirely original. Draw inspiration from the
festival's changing visual language without reproducing an edition's artwork.

## One spatial reference

Firsthand experience and comparisons with earlier maps and videos suggest
that the main stages and campsites stay in place across editions. Use one
shared layout as a working assumption. Check it against maps from multiple
editions and aerial imagery, and flag discrepancies rather than inventing
precision. There is no need for a separate geographic model per edition now.

The current illustrated plan is schematic. The [geographic view](geographic-map.md)
provides context for the grounds, not verified coordinates for individual
venues. This is an unofficial interpretation, not a GPS navigation tool.

As the layout is rebuilt, let landmarks and their markers share the same
position. Keep dimensions and placement independent of how each object is
drawn. Changing a canopy design should not require moving its marker or
rewriting selection and camera behavior.

## Geography before detailed artwork

Start with the [existing isometric diorama](isometric-art-direction.md).
It lets us judge the layout without committing to a final style.

1. **Shape the grounds.** Block out the lake, land, main paths and zones.
   Check whether the overview makes sense without labels.
2. **Add simple volumes.** Use basic stage shapes, tree clusters and tent
   rows to judge relative heights, density and sightlines.
3. **Compare styles on the same scene.** Use Dance Temple and its surroundings
   to compare the current style, pixel art and an organic, psychedelic
   illustration. Hold the layout, camera and zoom constant.

[Isometric NYC](isometric-nyc-reference.md) remains the main pixel-art
reference, not a technical commitment. Compare recognizability, artistic
character, production effort and performance on a phone before expanding
one treatment across the grounds. Defer a theme system and alternative
renderers until an experiment demonstrates a need for them.

## Judge the experience at two scales

- **Overview:** Can visitors recognize the shoreline, pick out major venues
  and follow the main paths with markers both visible and hidden?
- **Close-up:** Does zooming in reveal original details without obscuring
  paths or making places harder to select?

The [southwest shore pilot](isometric-shore-pilot/README.md) showed why both
checks matter: the planted bank clarified the trail up close but was hidden
by markers in the mobile overview. Use broad shapes for orientation and
save fine detail for discovery. Preserve the [mobile controls](mobile-map-experience.md),
accessible place list and static fallback as the artwork evolves.
