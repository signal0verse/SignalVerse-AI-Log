# SignalVerse forecast controls in the chart header

Date 2026-12-04, Asia/Kuala_Lumpur. Local preview on repository source `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`.

The scenario path toggle, settings and information controls have moved into the chart header with the daily and weekly switches and fullscreen control. A forecast icon beside the settings gear opens the weekly report. The report defaults to collapsed. Its two horizon errors, per-asset and per-week tables, and path visibility control remain available. Opening or closing a drawer leaves the current forecast path rendered. Only the weekly view shows the forecast icon.

Browser checks verified the tools in the normal and fullscreen headers, 13 forecast rows, mutual exclusion between the report and settings drawers, the path endpoint while the report was closed, daily and weekly navigation, and Escape returning focus to the icon without closing fullscreen. The narrow mobile test showed all seven header buttons within the viewport and no horizontal overflow in the report panel. Browser inspection found no console errors.

All 30 focused tests passed. The change is local. The application working tree remained clean and no source push or deployment was performed.
