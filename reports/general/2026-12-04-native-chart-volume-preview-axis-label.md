# Volume preview price labels and lighter gradients

The owner requested a right-axis price label when interacting with an
individual volume bar, brighter color endpoints, and 15% less opacity.
Pointer hover highlights a band. A click or tap pins its exact price range at
the corresponding height on the right edge, and activating it again clears
the pin. Buy bars use a mint-to-cyan gradient and sell bars a rose-to-yellow
gradient. Fill opacity is 23.8% for regular bars and 45.9% for the active bar,
a 15% relative reduction from the preceding preview. The chart uses the same
public BTC/USDT snapshot.

Local checks passed for the four gradient endpoints, volume totals, hover and
touch selection, event dismissal, frame switches, visibility, and resize.
The sandboxed browser verified a 64,000–65,000 right-axis selection on desktop
and a 75,000–76,000 selection within the chart at 390 pixels width. The browser
reported no console errors during the desktop check.

Preview source SHA-256:
`ec87fe64ccce2c18eb06d4ee3f0281552c88dadbb220163e84fb7b7fb011f228`.
This was a local preview revision without an application source commit, push,
or deployment.
