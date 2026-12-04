# SignalVerse asset search and unified analysis overview

Date 2026-12-04, Asia/Kuala_Lumpur. Local preview at repository source `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`.

The existing asset search and list now occupy the left side of the sticky Run Analysis bar in Persian, with the run action on the right and usage still visible. Search by name and symbol, list filters, watchlist and keyboard selection are retained. Fullscreen uses one active picker and remains open through asset changes and report loading. Escape closes an open asset list first.

The selected asset, current-price display and engine result now share one card. Desktop uses adjacent sections in the same frame with compact engine statistics. Mobile stacks the sections with a divider and no gap. Favorites, price states and the actual engine report fields remain available.

Browser checks confirmed DASH selection from the top bar, the Persian ETH alias, 196 visible crypto options, the BTC watchlist filter, and an ETH selection in fullscreen without leaving the dialog. The mobile view kept the search field on the same row as the run button, the list and card within the viewport, and the merged sections gapless. The browser console showed no errors. All 30 focused local tests passed. The application working tree was clean and there was no production deployment.
