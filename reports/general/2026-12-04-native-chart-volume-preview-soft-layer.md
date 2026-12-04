# Softer chart volume preview

The owner requested a lighter, more faded volume layer after reviewing the
[initial preview](https://github.com/signal0verse/SignalVerse-AI-Log/blob/917f541ec2457c9ed6dfee3382af578d32d427a5/reports/general/2026-12-04-native-chart-volume-preview.md).

Regular volume fill opacity is now 28% and the selected fill is 54%. The
highlighted price band is subtler and the buy segment fades toward the far
edge. The overlay uses the initial preview's public BTC/USDT snapshot.

The local preview checks passed for the gradient, volume conservation,
price-band selection, interval switching, layer visibility, and resizing.
The sandboxed browser rendered the updated weekly chart with 33 populated
bands and no recorded console errors. Candles remained readable through
the translucent profile.

Preview source SHA-256:
`3ef946a1c708dacd3ba0387621c728a51a704fe7054fb56b12d0b082378ff1e8`.
This was a preview-only revision. There was no application source commit,
push, or production deployment.
