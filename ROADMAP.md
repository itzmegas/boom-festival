# Boom Festival roadmap

**Next: reconstruct Boomland before adding more detail.** The interactive
map works, but the illustrated layout is still schematic. The next milestone
is a place returning visitors can recognize with the labels hidden.

The [project vision](docs/vision.md) explains what should stay geographically
faithful and where artists can take liberties. Versions below mark outcomes,
not release dates. Revisit later priorities as each milestone is tested.

| Milestone | Status | Outcome |
| --- | --- | --- |
| v0.1 · Interactive foundation | Available | Explore the schematic on desktop and mobile. |
| v0.2 · Geographic reconstruction | Research underway | Recognize the grounds without relying on labels. |
| v0.3 · Art direction | Planned | Choose a visual language using one comparable scene. |
| v0.4 · Festival artwork | Planned | Give each major area a distinct identity. |
| v0.5 · Exploration | Planned | Find places and understand their surroundings. |
| v1.0 · First public edition | Planned | Publish a tested, clearly unofficial experience. |

## v0.1 · Interactive foundation

Visitors can pan, zoom, rotate, hide markers, filter places and locate a
selection from the list. The static plan remains available without WebGL.
The [geographic view](docs/geographic-map.md) shows the surrounding area,
not verified positions for individual venues.

**Evidence:** [Mobile controls](docs/mobile-map-experience.md) and the
[shore pilot](docs/isometric-shore-pilot/README.md) document the baseline.
A manual phone check was positive. Broader device and assistive technology
checks remain open for release.

## v0.2 · Geographic reconstruction

[Research notes and DGT previews](docs/boomland-geography.md) include three
attendee-selected stage locations. Next: check the layout against Main Gate.

1. **Compare references first.** Gather maps from multiple editions, aerial
   imagery and firsthand observations. Record each source, its date and
   what it supports. Use the shoreline and recognizable junctions to compare
   orientation and scale. Flag conflicting or uncertain locations.
2. **Draft the ground plan.** Trace the lake, land, main paths, stages,
   campsites and service areas. Review relative distances and connections
   before modeling buildings. Start with one layout unless evidence shows
   meaningful differences between editions.
3. **Check scale in the diorama.** Use simple volumes for stages, trees and
   tents. Give each landmark and its marker a shared position so changing
   the artwork does not move the place.

**Ready when:** A returning visitor can identify Dance Temple, the camping
area and their relationship to the lake with labels and markers hidden.
Compare the result with the references, then turn markers back on and check
that selecting each place from the list focuses the correct landmark.
Keep uncertain placements explicitly approximate.

## v0.3 · Art direction

Compare the [current isometric style](docs/isometric-art-direction.md),
[pixel art](docs/isometric-nyc-reference.md) and an organic, psychedelic
illustration on the same Dance Temple scene. Use original artwork and hold
the layout, camera and zoom constant. Start with studies, not three renderers.

**Ready when:** Side-by-side overview and close-up comparisons support a
choice for the first edition. Record the tradeoffs in recognizability,
artistic character and production effort. Test the preferred treatment on
a phone before extending it across the grounds.

## v0.4 · Festival artwork

Extend the chosen treatment one area at a time. Start with recognizable
stage silhouettes, then add campsite density, vegetation, shoreline details
and small scenes visitors can discover up close.

**Ready when:** Major areas are distinguishable in the overview, paths stay
visible with markers on, and close-up details do not interfere with place
selection. Compare desktop, phone and static views against the ground plan.

## v0.5 · Exploration

Test a visitor journey: find a stage, inspect its surroundings and return
to the overview. Use observed friction to prioritize search, richer place
descriptions or nearby landmarks. Do not infer walking routes or travel
times from the illustration.

**Ready when:** Visitors can complete that journey by touch and keyboard
without losing their bearings. The place list remains usable independently
of the interactive scene.

## v1.0 · First public edition

Review locations, source credits and artwork rights. Verify that visitors
can distinguish the unofficial illustration from a navigation tool.

**Ready when:** Record results on physical iOS and Android devices for
loading, responsiveness and gesture handling. Check keyboard and screen
reader navigation, the static fallback and a blocked geographic embed.
Run the build and automated suites, resolve release blockers and document
remaining limitations before publication.
