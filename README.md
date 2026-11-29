# Cognition dashboard fixes

Visual fixes built from the Figma frames (file 5sPxBFPhKzOxGCEFqfI4tI) for review before they go into the live dashboard.
Each screen is a static page with no build step: open `<screen>/index.html`. Shared tokens, header, nav and buttons live in `shared/base.css`.

| Screen | Figma frame | Folder |
| --- | --- | --- |
| Team | P07 / Team (6:1721), Responsive / Mobile/Team (79:3972) | `team/` |
| Overview | P01 / Overview (6:746), Responsive / Mobile/Overview (79:3802) | `overview/` |
| Evidence | P06 / Evidence (6:1533), P06M (40:1526), P06MR (40:1563), Responsive / Mobile/Evidence (79:3937) | `evidence/` |

## Notes
- `*/assets/brand-ring.svg` is a placeholder. Use the production Brand / Ring asset.
- Controls are 36px on desktop and 44px below 1024px, as in the Figma responsive frames.
- The "Flow map" button in the Figma header is a prototype control and is not built.

## Overview: real numbers only
Every figure says whether it is Measured, Estimated or Not measured yet. Sample data is labelled.
- Real fields we already record: connected agents (hosts seen), saved memories, recorded usage (tokens), reported credits, pending review.
- Not measured yet: time saved (needs a baseline).
- "What an agent reused" needs reuse events to be recorded. If they are not, open `overview/index.html#reuse-empty` for the Not measured yet version of that card.
- Not rebuilt (not in the Figma frame): the Share Cognition card and the version toast.

## Evidence
Each result shows what happened, when, and where it came from, plus what it does and does not prove. Tabs follow the Figma frame; the "Preview" switch at the bottom (or `evidence/index.html#empty`) shows the "No evidence yet" state. The preview switch is for review only and is not part of the product page.

## Not fixed here (behaviour bugs, for the production repo)
See `bug-repros.md` for the Advanced workspace blank page, the website hero bug and the stuck sign-up.
