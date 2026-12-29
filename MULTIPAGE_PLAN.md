# AMP Multi-page Website Implementation Plan

Status: Approved for development, not yet deployed.
Baseline: approved dark navy / slate / orange / off-white design; original transparent AMP amplifier artwork. Preserve current live main branch until review.

## Pages
- index.html — concise home with upcoming event, mission, featured imagery
- events.html — upcoming events, full flyer and information
- past-events.html — archived events
- gallery.html — event-organized photo gallery and accessible image enlargement
- about.html — mission, story, original group photo
- get-involved.html — participation and Facebook contact

## Architecture
- assets/css/style.css — shared responsive design tokens, layout and components
- assets/js/site.js — navigation, gallery, event rendering and cache-aware asset references
- data/events.json — structured events: id, title, ISO date, venue, address, time, cause, performers, flyer, photos, description, confirmation
- Shared header/footer patterns on each static page; no server framework or paid hosting.
- Past/upcoming classification determined from date; avoid duplicated event copy.
- Preserve original files and meaningful accessible alt text; do not recreate official branding.
- Maintain fast loading and mobile responsiveness; use image dimensions and lazy loading.
- Cache policy: GitHub Pages controls response headers; use versioned asset filenames/URLs and deployment verification. Do not promise zero HTML caching.

## Confirmed event records
- 2027-01-17 Buy a Bag event at Scottish Dave's, 24 E Main St, Clinton CT. Doors 4 PM; music 4:30 PM. Flyer assets/images/flyers/scottish-daves.webp. Patrons contribute toward purchasing sleeping bags and coats to donate to DESK. Faculty Lounge, Elm City Collective, Raglan Ramblers, The Sandy Clams, The Rezistors.
- 2026-04-19 Care Out Loud, Spruce Coffee, 6–9:30 PM, benefit for Planned Parenthood.
- 2026-02-08 Music & More clothing drive, Spruce Coffee, noon–4 PM, benefiting DESK. Four newly supplied photos (AMP(2).webp, chrisand.webp, Seth.webp, stever.jpg) belong to this event; upload and commit binary assets before using in pages.

## Phases / acceptance
1. Create development branch; preserve main.
2. Extract CSS, implement navigation and six pages with consistent responsive styling.
3. Create and validate event JSON; render current and archived events accurately.
4. Commit the four new original photos and build event-linked gallery.
5. Verify links, all images, mobile layout, accessible text, event sorting, and cache/versioning.
6. Review development version before merge to main. Record commit SHA and deployment outcome.

## Guardrails
- Do not change approved dark theme or original artwork without user request.
- Do not invent event dates, affiliations, performers, or organizational status.
- Keep all source assets and cumulative project decisions in GitHub.

## Implementation progress — December 29, 2026
- Created all six HTML pages: Home, Events, Past Events, Gallery, About, Get Involved.
- Added shared CSS and JavaScript plus canonical data/events.json. Events are sorted and classified as upcoming/past by local date.
- Confirmed January event is **Buy a Bag** at Scottish Dave’s, raising contributions to purchase sleeping bags and coats for Downtown Evening Soup Kitchen (DESK) in New Haven.
- Added and verified all four original February 8 Spruce Coffee photos in this branch (commit e34f9c0); verified all three original event flyers.
- Gallery has descriptive alt text, responsive layout, and native-dialog enlargement; the Spruce Coffee past-event card links to its gallery section.
- GitHub source verification passed for page files and photo/flyer assets. Browser rendering, mobile interaction, and end-to-end event loading still require live preview testing; do not mark release approved until completed.
- Main branch remains the published site; do not merge without review.
