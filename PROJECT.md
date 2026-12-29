# AMP website — project record

## Purpose
Build and maintain a free, accessible, mobile-friendly public website for the volunteer community arts and music group operating in the Greater New Haven / Connecticut Shoreline area.

## Source of truth
This GitHub repository is the authoritative home for the website code, content decisions, project documentation, and original approved assets. Commit meaningful changes with descriptive messages. Never represent an uncommitted change as deployed.

## Branding decisions
- The actual user-provided orange guitar amplifier logo on navy background is the primary brand asset. Do **not** recreate its lettering as ordinary heading text or replace it with generated artwork.
- The artwork contains “AMP it UP!”, “POWERED BY THE PEOPLE”, and “Community Action Through Art, Music & Performance.”
- **Unresolved:** the group's official organizational name may be “AMP” or “AMP it UP.” Confirm before formalizing the name in prose. “Artists and Musicians for Progress” is the expansion previously provided.
- Use the logo as an image in the site header and homepage.

## Editorial rules
- Only include verified AMP-organized or AMP-co-organized events in the official archive. A Facebook group post alone does not establish AMP involvement.
- The Café RYB Ives Toy Drive is **not** an AMP event and must not be archived as such.
- Do not invent years, dates, organizers, charitable outcomes, or impact figures.
- Keep past-event candidates provisional until event identity and date are verified.
- Facebook group: https://www.facebook.com/groups/2086770375409105
- The group is ad hoc; do not claim formal nonprofit/501(c)(3) status.

## User-provided media — 2026-12-28
Files supplied in chat (original images; preserve them without AI edits):
- AMP(1).webp — official amplifier logo.
- AMP_Crew(1).webp — group photo; the standing man in the background is not a member.
- cafe9(1).webp — Café Nine exterior with AMP banner.
- Lisa(1).webp — drummer at AMP event.
- PlannedParenthood(1).webp — Care Out Loud flyer (April 19, 2026; confirmed by Facebook event screenshot).
- ScottishDaves(1).webp — Buy a Bag event flyer (Scottish Dave’s is venue); confirmed Sunday January 17, 2027; stored at assets/images/flyers/scottish-daves.webp.
- Spruce(1).webp — February 8, 2026 coat/warm clothing drive flyer; confirmed by Facebook event screenshot.
- SteveR(1).webp — musician performing in front of AMP banner.
These image bytes were uploaded to the conversation; their presence in this documentation does **not** mean they are committed to GitHub. Check the repository before making that claim.

## Confirmed event dates (user-provided Facebook screenshots, 2026-12-28)
- **Care Out Loud** — Sunday, April 19, 2026, 6:00 PM (screenshot; flyer says 6:00–9:30 PM). Past event.
- **Music & More — Benefit Clothing Drive** — Sunday, February 8, 2026, noon–4:00 PM. Past event.
- **Next event — Buy a Bag**, Sunday January 17, 2027, Scottish Dave’s, 24 E Main St, Clinton, CT. Doors 4 PM, music 4:30 PM. Flyer at assets/images/flyers/scottish-daves.webp. Faculty Lounge, Elm City Collective, Raglan Ramblers, The Sandy Clams, The Rezistors; raffles and Mixtape Bingo; patron contributions toward purchasing sleeping bags and coats for donation to Downtown Evening Soup Kitchen (DESK) in New Haven. This is an upcoming event, not a past event. Date confirmed by user Dec 28, 2026.

## Site scope
Home, upcoming events, past events, About, and get involved. GitHub Pages hosts a static site from main/root; avoid paid infrastructure. Maintain mobile responsiveness, accessible image alt text, and fast loading.

## Immediate next work
Commit the original image files under assets/images, replace the existing text-based brand with the real logo, add real event imagery, and confirm archive years and organizational naming. Test and verify the live GitHub Pages deployment.


## Multi-page site release — December 29, 2026
- Six pages: index.html, events.html, past-events.html, gallery.html, about.html, get-involved.html.
- Shared styling and events renderer at assets/css/style.css and assets/js/site.js; data/events.json canonical events.
- Four original February 8, 2026 Spruce Coffee photos committed under assets/images/photos/spruce-2026-02-08/.
- January 17, 2027 event title is Buy a Bag, held at Scottish Dave’s; donations purchase sleeping bags and coats for DESK in New Haven.
- Static checks: HTML structure, internal page targets, JSON parse and event fields, image existence, shared CSS, gallery references passed. Browser visual verification pending after deployment.
