# The Nachmund Gauntlet — Campaign Dashboard (v4)

## Fixes Applied in `index.html`
- Escaped the unescaped `10"` quote inside `SNAPSHOT_DATA.sectorBonuses` (which previously caused a JS `SyntaxError` before `init()` ran).
- Added payload validation and safe array fallbacks in `render()` and `renderCharts()` so unexpected Apps Script fields cannot stall the UI.
- Added `cache: 'no-store'` and console error logging in `init()`, while guaranteeing `setLoading(false)` runs in `finally`.
