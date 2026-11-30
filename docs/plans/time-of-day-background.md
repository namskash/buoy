# Time-of-day bubble background

Give the bubble container a subtle sky-inspired background based on the user's local time.

- **Morning (6–11):** soft peach and pale blue.
- **Day (11–17):** light sky blue.
- **Sunset (17–20):** warm orange and muted pink.
- **Night (20–6):** deep navy blue.

## Plan

1. Determine the period from the browser's local time on load and refresh it when the period changes or the page becomes visible again.
2. Apply a period-specific gradient to `.canvas-wrap`, leaving the rest of the app unchanged. Transition gently between backgrounds and respect reduced-motion preferences.
3. Check bubble, label, and empty-state contrast in each period and both existing themes; adjust colors as needed. Verify the time boundaries and behavior across midnight.
