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
| Dwarf planets | Pluto (true Kepler ellipse, e = 0.25) |
| Small bodies | Asteroid belt, Jupiter Trojans, Kuiper belt (wide view) |
| Extras | A periodic comet (e = 0.72) with a sun-pointing tail, and Voyager 1 as a hidden easter egg at the edge of the system |

Orbital periods, distances, and mean longitudes are seeded from JPL/J2000
approximate elements. Eccentric orbits (comet, Pluto) are solved with a real
Kepler equation solver, not circles.

## Planet positions

Planetary longitudes and distances are computed from the JPL Standish
approximate Keplerian elements ("Keplerian Elements for Approximate
Positions of the Eight Major Planets", E. M. Standish, JPL Solar System
Dynamics, https://ssd.jpl.nasa.gov/planets/plan_ka_eph.html), valid
**1800 AD – 2050 AD**. Positions are heliocentric, ecliptic-plane
projected (orbital inclination ignored), and verified on 2026-12-22
against live JPL Horizons data: max angular error 0.25°, heliocentric
distances within 0.01 AU. Displayed orbit radii are compressed for
visibility, but each planet's direction and relative ordering are true.
Outside 1800–2050 the elements' linear rates drift and positions should
be considered approximate.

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
  for the current date (JPL mean elements), then continue integrating from there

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
