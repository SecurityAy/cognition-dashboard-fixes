# Bug reproduction notes (for engineering)

Source: the bug file the team shared. I only had still frames from the clips, not the clips themselves, so everything below is what the stills show. Items marked **Confirm from clip** are the exact clicks or timings the stills cannot show. Please fill those in before handing to engineering.

## 1. Advanced workspace shows a blank page
- Page: `lamlab.ai/cognition/dashboard/workspace` (visible in the address bar of the still), signed in, light theme.
- Steps shown: open the dashboard Overview, then click **Advanced workspace** in the left sidebar.
- What happens: the sidebar item becomes active and the page title reads "Advanced workspace", but the content area underneath is completely empty. No content, no loading indicator, no error message. The clip timestamp in the still reads 00:17.
- Expected: the workspace loads, or a loading state and then an error with a Retry action.
- Confirm from clip: how long the page stays blank, whether it ever fills in, browser and window size, and the failing network request or console error (DevTools, Network tab, filter Fetch/XHR).

## 2. Website bug on the marketing page
- Page: `lamlab.ai/cognition` (hero "Stop teaching your coding agent the same lesson twice", purple-to-green gradient, isometric illustration).
- What the still shows: the hero gradient sits inside a grey frame with a vertical bar on the right edge instead of running full width, and a video play control is overlaid. The still does not show what the user clicked or what broke.
- Expected: the hero spans the full width of the window with no grey frame or stray scrollbar.
- Confirm from clip: the exact click or scroll that triggers it, browser and window size, and whether it appears on load or only after an interaction. The play control in the still looks like the clip player, not the site, so check that this is not just the recording.

## 3. Stuck sign-up (a lost user)
- Page: the Clerk "Create your account" modal ("Welcome! Please fill in the details to get started.", "Already have an account? Sign in", "Secured by Clerk"), opened over the onboarding page that has "Finish later" and "Book setup help" links and a Continue button behind it.
- What the still shows: the modal and the page behind are greyed out, and the modal shows no input fields, only the heading, welcome line and footer. The user cannot continue. The note in the bug file says a potential user was lost here, and the visitor list in the other still shows a recent visitor.
- Expected: the form fields (email or provider buttons) are visible and usable, and Continue works.
- Confirm from clip: how the user reached the modal (which button), whether the fields never appear or disappear after a moment, browser, device and any ad blocker or privacy mode, and the Clerk and console errors at that moment.
