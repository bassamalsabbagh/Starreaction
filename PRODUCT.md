# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Hackathon judges** at NASA Space Apps Challenge 2026, Amman. They see the product in a demo
  and need to understand the idea and where its data comes from.
- **The team itself** (4 people). They use the app while building, rehearsing and presenting.
- **Open:** whether there is any wider audience beyond the event (for example students, the public
  or mission planners). This is undecided and should not be assumed.

## Product Purpose

StarReaction · CLPS Lander Advisor is a planning tool for Moon landing sites, focused on the lunar
south pole and NASA Commercial Lunar Payload Services (CLPS) landers. For one place and one set of
dates it answers:

- does the mission get sunlight for power;
- is the Earth in view to talk home;
- how long both last, and when the best window is;
- what changes if the launch slips.

**Project status:** built by a team of four for the NASA Space Apps Challenge 2026, Amman
(November 14–15, 2026). The live app is at <https://bassamalsabbagh.github.io/Starreaction/>.

## Positioning

**Checks, not scores.** A place passes or fails each of the mission's needs (the Sun up, the Earth
up, both together), and places are compared in real units such as the usable window in days. There
are no weighted scores.

- **The mission's needs are the user's own,** set in the Mission step.
- **Sourced and transparent:** every mission fact, coordinate and lander constraint has a cited
  source in `docs/DATA_SOURCES.md`. Checks and measures are documented in
  `docs/LANDER_RULES.md` before they are coded.

## Operating Context

- **Event:** NASA Space Apps Challenge 2026, Amman, November 14–15, 2026.
- **Use:** shown live in a demo to judges and rehearsed by the team (see `docs/DEMO_SCRIPT.md`).
- **Development:** Claude Code with four project agents (`.claude/agents/`):
  `lunar-data-researcher`, `frontend-map-engineer`, `ranking-expert` and `qa-reviewer`.

## Capabilities and Constraints

**Built** (see `README.md`, "What it does"):

- **Plan** in four steps: Location, Mission, Dates and Results.
- **Results:** the hours with the Sun up, the Earth up and both, a pass or fail for each check,
  the horizon view, the best window, other dates and night survival.
- **Compare:** up to four past landings side by side for the same mission and dates.
- **Launch slipped?** An optional assistant reads a delay described in plain words; the Mission
  form does the same job by hand.
- **Moon Power Lab:** how big a battery a lander needs to survive the Moon night.

**Not built:** the slope check. Results assume a smooth Moon, so crater rims and hills do not
block the Sun or the Earth yet (`docs/KNOWN_ISSUES.md` KI-014). The visibility map layers are
previews.

**Technical constraints:**

- A static front end: Vite, React, TypeScript and CesiumJS (Moon ellipsoid, no Cesium ion).
- No backend, database, authentication or paid APIs. The one exception is a single Vercel server
  function, `api/slip.ts`, for the optional "Launch slipped?" assistant (decision log in
  `docs/LANDER_RULES.md`). The app works fully without it.
- Offline Python scripts in `scripts/data/` prepare the terrain data. They never ship to the
  browser.

**Map constraints:**

- **Never use Earth basemaps for the Moon.**
- **Coordinates:** latitude north-positive and longitude east-positive, in degrees
  (`data/sites.json`).

**Terminology:**

- **CLPS:** Commercial Lunar Payload Services.
- **Selenographic coordinates:** lunar latitude and longitude.

**Open:** the competition rules on pre-event work and AI-tool use (`docs/KNOWN_ISSUES.md`
KI-005).

## Brand Commitments

- **Name:** "StarReaction · CLPS Lander Advisor".
- **Voice:** scientific and precise, and never overstating certainty. UI copy labels estimates,
  approximations, placeholders and team assumptions as such.
- **No NASA endorsement:** the product must not claim or imply NASA endorsement or scientific
  validation.
- **Design:** see `DESIGN.md`.

## Evidence on Hand

- **Sun and Earth positions:** JPL Horizons at the four landing sites and the app's own engine
  elsewhere, checked against each other (`docs/HORIZONS_CHECK.md`).
- **Terrain:** NASA LOLA elevation data (`docs/ELEVATION_DATA.md`).
- **Past landings:** IM-1 Odysseus, IM-2 Athena, Blue Ghost Mission 1 and Chandrayaan-3 Vikram,
  each with its sources (`data/sites.json`).
- Every source is listed in `docs/DATA_SOURCES.md`.

**Not available, so do not fabricate:** testimonials, users, usage metrics, endorsements, awards
and press.

## Product Principles

1. **Sourced and transparent.** No source, no data. If a value cannot be cited, it is marked
   Unknown or left out; it is never guessed.
2. **Show the reasoning.** Every pass or fail comes with the hours behind it, so judges can audit
   it.
3. **Label certainty honestly.** Placeholder, provisional, assumption and illustrative states are
   visible in the UI, not hidden in the docs.
4. **Moon-native, not Earth-borrowed.** No Earth tiles and no Earth distances. Projection and
   coordinate choices are explicit and documented.
5. **Demo-able over ambitious.** Prefer a small, working, honest feature to a large, fragile one.
   The app stays runnable at all times.
