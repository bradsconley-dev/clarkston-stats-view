# Clarkston view-only stats (clarkston-stats-view)

Public, read-only page for the Clarkston Basketball Stat Tracker: https://bradsconley-dev.github.io/clarkston-stats-view/?view=<teamId>

Why it is a separate site: the installed full app (https://bradsconley-dev.github.io/clarkston-stats/) owns every URL under /clarkston-stats/ on Android Chrome,
so view links there opened the full app. This site is outside that scope and deliberately has **no web app manifest and no service worker**: "Add to Home screen" /
"Add to Home Screen" then saves a plain shortcut to the exact `?view=<teamId>` address on Android Chrome and iOS Safari. The page keeps all data in memory (it never reads or
writes localStorage) and does not use Firebase Auth.

Files: `index.html` (generated; do not edit by hand), `icons/`, `.nojekyll`. Built by `_build_v2246.py` in the stat-tracker project (also builds the full app).
Opened without `?view=...` it shows "Open the view-only link from your coach to see live stats." and does not redirect.
Version: v2.2.46.
