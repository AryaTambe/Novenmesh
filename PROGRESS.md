# Work in progress

## Request
- Correct the route geometry on the live map in `index.html`.
- Preserve the existing design and page content while fixing visual flaws.
- Move the tiffin/canteen notice into a bold band immediately before the rules section.
- Prevent reporting-countdown text from colliding or overflowing.
- Keep this progress note updated.

## Current status
- Confirmed the live map uses straight Leaflet polylines between stop markers.
- Replaced the straight lines with routed OpenStreetMap road/walking geometry, keeping the existing stop markers and route controls.
- Updated the metro route origin to the user's Exit A2 pin in front of Siddhivinayak Library, including the outbound Google Maps link.
- Moved the tiffin notice before Rules and made it a full-screen pinned lime panel that releases into the section.
- Verified the notice pins for one viewport of scrolling at mobile size and releases cleanly into Rules; short-height and reduced-motion layouts fall back to normal flow.
- Increased reporting-heading line spacing and offset the highlighted deadline phrase to prevent collisions; constrained the live countdown note so it wraps safely.
- Restored the ticker's scroll-linked horizontal motion without duplicating its messages. Its movement now spans the time the band is visible, so the first and last text positions are reachable before it leaves the screen.
- Removed the ticker's horizontal page gutters so the lime band runs full-bleed across the viewport without causing document overflow.
- Kept both ticker messages readable when reduced motion is enabled by wrapping them into centered lines instead of moving them.
- Made the tiffin notice more polite.
- Turned Rules into a pinned scroll stage like Routes: each rule enters and exits in alternating directions, with a compact layout for shorter screens and a normal-flow fallback when pinning is unsuitable.
- Replaced the Rules' large sideways slides with a restrained crossfade, alternating 18px vertical drift, and a slight scale change; used a smoother easing curve and overlapping handoffs. Scroll-frame layout reads are batched before style updates to reduce stutter.
- Added a contrasting border to the back-to-top button so it remains visible over the lime callout.
- Checked the full-width ticker and pinned Rules cards at mobile and desktop sizes; sampled the new mobile transition to confirm the gentler movement, no blank handoff, and one settled card at a time.
- Added a compact final footer credit for NAVONMESH with a heart-symbol maker credit and LinkedIn/GitHub links kept together.
- Removed the trial college logo and centered the smaller NAVONMESH mark on mobile.
- Changed the map-to-notice sequence into a pinned scroll scene: the map stays behind the notice as it rises from below, then both move up to reveal Rules. Added a viewport-fit layout for the pinned map and notice.
- Checked the pinned transition at phone and desktop sizes, verified that the note exits into Rules without horizontal overflow, and confirmed the short-height and reduced-motion fallbacks.
- Clarified that participants need to bring food only; drinking water is available at the college.
- Kept the final Rules card visible through the end of the pinned sequence so it scrolls away with the section instead of fading early.
- Replaced the generic favicon with the NAVONMESH logo mark and added Open Graph/Twitter share metadata with clearer hackathon venue and directions text.

## Next
- Recheck on the user's device and continue with any remaining visual feedback.
