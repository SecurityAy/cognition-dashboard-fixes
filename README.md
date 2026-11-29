# Cognition dashboard fixes

Visual fixes built from the Figma frames (file 5sPxBFPhKzOxGCEFqfI4tI) for review before they go into the live dashboard.
Each screen is a static page with no build step: open `<screen>/index.html`. Shared tokens, header, nav and buttons live in `shared/base.css`.

| Screen | Figma frame | Folder |
| --- | --- | --- |
| Team | P07 / Team (6:1721), Responsive / Mobile/Team (79:3972) | `team/` |
| Overview + ROI | P01 / Overview (6:746), evidence rules from P06M (40:1526) | `overview/` |

## Notes
- `*/assets/brand-ring.svg` is a placeholder. Use the production Brand / Ring asset.
- Controls are 36px on desktop and 44px below 1024px, as in the Figma responsive frames.
- The "Flow map" button in the Figma header is a prototype control and is not built.

## Overview and ROI: what is real and what is a proposal
Every figure on the Overview says whether it is Measured, Estimated or Not measured yet, and sample data is labelled, following the evidence rules in the Figma file ("no invented figures", baseline needed before claiming time saved).
- Real fields in production today: workspace connections ("Hosts seen"), recorded usage (tokens), reported credits, approved skills, pending review.
- Proposed, need data confirmation before they ship: "Sessions that started with a lesson", "Repeat corrections avoided" (estimate method to be defined), "Time saved" (needs a baseline).
- Not rebuilt (not in the Figma frame): the Share Cognition card and the version toast.

## Not fixed here (behaviour bugs, for the production repo)
- Advanced workspace shows a blank page.
- Clerk "Create your account" modal appears dimmed and unusable.
