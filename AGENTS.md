# usbc-pinout

Interactive USB-C pinout visualizer. Single static `index.html`, no build, no deps.
Open directly in a browser (or `python3 -m http.server`).

- Click a **standard** (PD 3.1 EPR, USB4, DP alt, …) → required pin groups light up, rest dim; group cards + blurb appear below; hovering a card spotlights just that group.
- Click a **pin** (either diagram) → reverse lookup: group blurb, differential/orientation pair (kept in sync across receptacle + plug), and every standard that uses it.

## Data model (all in the `<script>` block)

- `GROUPS` — 8 groups: gnd, vbus, cc, usb2, ss1, ss2, sbu, vconn (color + blurb).
- `PINS` — receptacle pinout; plug is the horizontal mirror via `PLUG_OVERRIDE` (plug B5 = VCONN, single CC).
- `NETS` — pair memberships (differential pairs + CC/SBU orientation pairs).
- `STANDARDS` — each is just `{name, cat, groups:[...], blurb}`; adding a standard = adding one entry.

Key fact encoded: PD ≤100 W needs only VBUS/GND/CC; PD 3.1 EPR additionally lights SBU + VCONN because the >20 V unlock is gated on reading the cable's E-Marker chip.
