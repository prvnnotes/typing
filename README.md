# Kataria Typing Assessment Portal — Version 2.5

## Critical timer/result bug fix
- Fixed the result transition failure: the result page's explanatory message was removed from the HTML, but old JavaScript still tried to update it. That null reference stopped the result screen from appearing.
- Removed the stale DOM update.
- Reworked countdown timing to use an absolute deadline and calculate remaining seconds from the current time.
- Timer checks every 200 ms, updates the displayed seconds, and triggers completion as soon as the deadline is reached.
- Added a running-state guard so completion is handled only once.
- Resets timer deadline on restart and when returning home.

## Preserved
- Approved v2.4 result layout, including highlighted Net WPM and Accuracy and Gross-vs-Net WPM/CPM chart.
- Existing scoring and accuracy calculations.
- 1, 3, 5 and 10-minute durations.
- Full-width desktop typing screen, sticky live metrics, Restart button and official Kataria logo.
- Existing random paragraph selection and character feedback.
