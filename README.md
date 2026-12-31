# ☀️ Solar System Simulation

A single-file, dependency-free solar system simulation that runs in any modern
browser — desktop or mobile. No build step, no server, no installs: just open
`solar_system.html`.

## Quick start

Double-click `solar_system.html` (or drag it into a browser tab). That's it.

## What's in the simulation

| Category | Bodies |
|---|---|
| Star | Sun (with animated flare particles) |
| Planets | Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune |
| Moons | Luna, Io, Europa, Ganymede, Callisto, Titan |
| Dwarf planets | Pluto (true Kepler ellipse, e = 0.2488) |
| Small bodies | Asteroid belt, Jupiter Trojans, Kuiper belt (wide view) |
| Extras | A periodic comet (e = 0.72) with a sun-pointing tail, and Voyager 1 as a hidden easter egg at the edge of the system |

Orbital periods, distances, and mean longitudes are seeded from JPL/J2000
approximate elements: the eight planets from the Standish table, Pluto and the
comet from their own Keplerian elements. Eccentric orbits are solved with a
real Kepler equation solver, not circles. See "Planet positions: source and
validity" below for sources and verified accuracy.

## Controls

### Desktop
- **Scroll** — zoom
- **Drag** — pan
- **Click a body** — select it and lock the camera on it
- **Esc** or drag — release the camera
- **← / →** — adjust simulation speed
- **Hover** — tooltip with body name and type

### Mobile
- **One-finger drag** — pan
- **Pinch** — zoom (sticky tracking, stays anchored under your fingers)
- **Tap a body** — select and follow
- **☰ button** — show/hide the control panel
- The layout adapts to small screens; pinch is tracked by touch identifier so
  it survives reordered/dropped fingers, and iOS page-zoom gestures are blocked.

### Time controls
- **Speed slider** — logarithmic scale from *Real time* (1 sec/sec) up to
  *1 year/sec*
- **Preset buttons** — Real, 1m/s, 1h/s, 1d/s, 1w/s, 1mo/s, 1y/s
- Default is **1 month/sec**
- **⏸ Pause** — freeze the simulation
- **↺ Reset view** — restore the default camera

## Toggles

- **Orbits** — show/hide orbit paths
- **Labels** — show/hide body labels
- **🔭 Wide view (Kuiper belt)** — logarithmic rescale so Neptune, the Kuiper
  belt, and Voyager 1 all fit on screen
- **📅 Real positions (today)** — snap the planets to their actual positions
  for the current date (JPL Standish approximate elements), then continue
  integrating from there. Unchecking it returns to the J2000 epoch. Luna uses
  the Meeus lunar series; the five giant-planet moons use the embedded JPL
  Cartesian ephemeris table (see below).

## Planet positions: source and validity

Planetary longitudes and distances are computed from the **JPL Standish
approximate Keplerian elements** — E. M. Standish, *"Keplerian Elements for
Approximate Positions of the Eight Major Planets"*, JPL Solar System Dynamics
(https://ssd.jpl.nasa.gov/planets/plan_ka_eph.html). The full element set
(a, e, i, mean longitude L, longitude of perihelion ϖ, node Ω, plus per-century
rates) is embedded in `solar_system.html` as the `STANDISH` table and solved
at runtime with a Kepler-equation solver (`planetState()`).

- **Validity range: 1800 AD – 2050 AD.** Outside that window the elements'
  linear rates drift and positions should be considered approximate.
- **Accuracy:** verified on 2026-12-22 against live JPL Horizons data
  (heliocentric ecliptic positions): max angular error **0.25°** (Saturn;
  all other planets ≤ 0.15°), heliocentric distances within **0.01 AU**.
- Positions are heliocentric and projected onto the ecliptic plane
  (orbital inclination ignored for the 2D view). Displayed orbit radii are
  compressed for visibility, but each planet's direction and relative
  ordering are true.
- **Pluto** is not in the Standish table (it covers the eight major planets);
  it uses its own Keplerian elements in the `PLUTO` object, solved by the same
  Kepler solver. Verified 2026-12-23 against JPL Horizons (DE440) over
  1800–2050: longitude within **1.4°** and distance within **~2 AU** worst-case
  (~0.1 AU for current dates). The mean anomaly at J2000 is L − ϖ = 14.85° —
  an earlier version mistakenly used the mean longitude itself, which put
  Pluto ~169° off.
- **Moon** -- not in the Standish table. Luna is drawn at its true geocentric
  ecliptic longitude from the 60-term lunar series in Meeus, *Astronomical
  Algorithms* (2nd ed.), ch. 47, Table 47.A, embedded verbatim as `MOON_A`
  and evaluated by `moonLonDeg()` (the old fixed-phase placeholder is gone).
  Verified: reproduces the book's worked example (JDE 2448724.5 -> 133.1606°
  vs. the book's 133.1627°, Delta ~= 8") and matches JPL Horizons for
  2026-12-30 once the ~0.42° J2000-vs-equinox-of-date precession offset is
  accounted for (noted in the code comment). The 60-term truncation is ample
  for a 2D view.

### Giant-planet moons: source and validity

Io, Europa, Ganymede, Callisto, and Titan do **not** use extrapolated mean
motion. Their positions come from embedded **JPL Horizons Cartesian state
vectors** (J2000 ecliptic frame, planet-centered, kilometers), retrieved for
2000-01-01 through 2050-01-01. The HTML stores quantized 16-bit coordinates
and interpolates them with a centered 12-point Lagrange stencil; padding
samples at both ends avoid boundary artifacts. No network request is made when
the simulation runs.

- **Sampling:** Io 6 hours, Europa 12 hours, Ganymede 1 day, Callisto and Titan
  2 days. The table includes at least 16 padding samples on each side of the core.
- **Validation:** independent off-grid Horizons positions across the full table
  gave a worst angular error of **0.0058°** (Titan); Io, Europa, Ganymede, and
  Callisto were below **0.0043°**. Quantization and interpolation errors are
  far below what is visible in this compressed 2D simulation.
- **Validity:** the measured table covers **2000–2050**. Outside that window the
  code falls back to the previous two-epoch osculating-element approximation,
  so positions there should be treated as approximate.
- The display keeps its schematic moon radius, but uses the ephemeris direction
  and the live 3D range for the moon readout. The screen y-axis flip is applied
  once, consistently with the planets.

For reproducibility, `generate_moon_tables.py` fetches and packs the source
table, `validate_table.py` performs the independent Horizons checks, and
`moon_tables.json` holds the generated data. These are optional development
artifacts; the simulation itself needs only `solar_system.html` and makes no
network requests.

## Stats for nerds

The **📊 Stats for nerds** button opens a live readout: simulated date, speed,
object counts (planets, moons, asteroids, Kuiper objects, flare particles),
camera zoom, and what the camera is following.

## Files

| File | Purpose |
|---|---|
| `solar_system.html` | The simulation — everything (HTML/CSS/JS) in one file |

## Technical notes

- Pure Canvas 2D rendering; no libraries, no network requests — works offline.
- `devicePixelRatio` is capped at 2.5× to keep fill-rate sane on high-DPI phones.
- Camera follow-lock keeps the selected body centered while time runs.
- Flares, comet tail, and star field are lightweight particle systems tuned
  for mobile performance.
