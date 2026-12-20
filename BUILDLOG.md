# Build log — Entropy Forge — key strength laboratory

Competition: Syntax Hacks 2026 (target only; the slot went to another project, so this build is unplaced)
Rules page: https://syntax-hacks-2026.devpost.com/
Submission window (as stated on that page): Dec 2026 – Jan 17, 2027 5:00pm EST

All times are Cairo (EET, UTC+2) with UTC in brackets. The work below was done inside the competition window.

## Timeline
- **2026-12-20 16:30 (14:30 UTC)** — Project chosen: keyspace/entropy instrument for the security and privacy theme.
- **2026-12-20 16:31 (14:31 UTC)** — First source file written: page structure, palette, intro, hero noise canvas.
- **2026-12-20 16:31 (14:31 UTC)** — Computation engine written: pool size, log2 entropy, keyspace, crack times, empirical Shannon entropy.
- **2026-12-20 16:32 (14:32 UTC)** — First build with base64 fonts; first render and interaction pass.
- **2026-12-20 16:33 (14:33 UTC)** — Layout fixes: readout size, ladder scale relative to 128 bits.
- **2026-12-20 16:34 (14:34 UTC)** — Phone check failed: entropy ladder row 442px wide at a true 390 viewport. Rebuilt the row as flex with a shrinking track and min-width:0 on grid children.
- **2026-12-20 16:35 (14:35 UTC)** — Fixed a real console error: with ?skipintro the intro was removed before the hex ticker started, so the ticker threw on every tick. Guarded.
- **2026-12-20 16:35 (14:35 UTC)** — Re-verified at true 390 and 1280 via DevTools device metrics; screenshots re-taken.

## Verification (run after the last source change)

- Headless Chrome 159 via DevTools Protocol, Emulation.setDeviceMetricsOverride at 390×844 and 1280×900.
- Horizontal overflow: scrollWidth − innerWidth = 0 at both widths (390/390 and 1280/1280).
- Console errors and uncaught exceptions: 0 at both widths, with and without the intro.
- Controls exercised: 11 buttons, 3 sliders, 1 text input, 1 select; page re-measured after interaction.
- Arabic characters in rendered text: 0.
- No http/https reference in the file; fonts embedded as base64.

## Artefact

- File: `entropy-forge.html`
- SHA-256: `ac0c2993e68a672bf537ff11f8d1d611c2831ab5de55c96aace47706d72f5f69`
- Size: 364361 bytes

## Notes

- The four attack speeds are stated assumptions, not measurements; the limits card says so on the page.
- The empirical Shannon figure is a lower bound on compressibility, not a security measure; the page says so.
