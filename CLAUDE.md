# CLAUDE.md — UniMelb Room Finder

> This file is the persistent brief for Claude Code sessions on this project.
> Claude Code reads it automatically at the start of every session. Keep it
> updated as findings land — especially once the room-type signal is identified
> (see "The open problem" below).

## What this project is

A personal web tool to find learning spaces — **tutorial rooms, lecture
theatres, and "flexible learning spaces"** — organised **by building** at the
University of Melbourne (Parkville). Primary use case: quickly finding a study
spot by seeing what rooms exist in a given building. Personal use only; don't
republish MazeMap's data.

Treat this as a ~1–2 day project. Keep solutions proportionate.

## Where we are right now (verified 2026-09-14)

- **Parkville `campusId` = 200.** Verified: `GET https://api.mazemap.com/api/campus/200/`
  returns `{"campusId": 200, "name": "Parkville Campus", ...}` with no auth.
- **Room identifiers follow the pattern `PAR;<building>;<floor>;<room>`** — e.g.
  `PAR;160;0;G50` is Parkville, building 160, ground floor, room G50. This gives
  us building grouping essentially for free by parsing the identifier. **Caveat:**
  the floor segment is not a usable z-level (e.g. `PAR;158;0.1;B04` is basement
  B1 with `z: -2`). Use the POI's own `z` / `floorId` for map z-levels, and the
  identifier only for building/room grouping.
- **The auth blocker is retracted.** On 2026-09-14 every raw Data API endpoint
  below answered cold `curl` requests with HTTP 200 and no cookie/token, and sent
  `Access-Control-Allow-Origin` echoing both `null` (a `file://` page) and
  `http://localhost:8000`. The earlier 401s were either transient or specific to
  a different endpoint set. **Decision: use the raw HTTP endpoints directly**
  (simpler, no 100-row cap). Keep the SDK for map rendering only. If 401s return,
  the SDK's `Mazemap.Data.*` methods (listed below) are the fallback — they do the
  token handshake automatically.
- `index.html` (rewritten 2026-09-14) loads all wanted rooms via the per-type
  endpoint (3 requests, ~540 KB, no row cap), resolves type IDs by name with
  hardcoded fallbacks, caches in `localStorage` for a week, renders the list
  independently of the map, and on expanding a building fetches that building's
  POIs once to surface untagged rooms with teaching-word names. Map dots are
  floor-aware via `map.on("zlevel")` + `map.getZLevel()`: off-floor dots are faint
  (50% opacity) and labelled with a short floor code (symbol layer, font
  `DIN Offc Pro Bold`, the only bold face in MazeMap's default style).
  Lecture theatres are size-filtered: floor area (shoelace on the polygon) must
  exceed the median flexible+collaborative area, measured 2026-09-14 at 51 m².
  That removes 8 of 68 (all 1–34 m²: B04/B12/B13 in 158, U201 in 176, N335 in
  181, B107 in 379, two unidentified); the smallest genuine theatres (W401 66 m²,
  Chisholm 84 m², Cuming 88 m²) survive. See "Known gaps".

### Verified raw endpoints (all `https://api.mazemap.com`, no auth, CORS open)

| Purpose | Endpoint | Notes |
|---|---|---|
| Campus metadata | `/api/campus/200/` | name, centre, geometry |
| POI types for campus | `/api/campus/200/poitypes/` | 45 types, **incomplete** — omits e.g. 54076, Kitchen, Stairs |
| All POIs of one type | `/api/campus/200/pois/?typeid=<id>&srid=4326` | `limit: 2000`, `fromid` pagination; `/api/pois/?typeid=&campusid=` 301-redirects here |
| All POIs on campus | `/api/campus/200/pois/?srid=4326&fromid=0` | 2000 per page (~2 MB each) |
| Buildings + floors | `/api/buildings/?campusid=200&srid=4326` | 120 buildings, 553 floors, 3.2 MB — cache it |
| POIs on one floor | `/api/pois/?floorid=<id>&srid=4326` | |
| POI by identifier | `/api/pois/?identifier=PAR%3B160%3B0%3BG50&campuscollectiontag=unimelb&srid=4326` | semicolons **must** be URL-encoded or you get `{"pois": []}` |
| Text search | `/search/equery/?q=<text>&campusid=200&rows=100&start=<n>` | hard cap 100 rows/page; titles contain `<em>` tags; wildcard `q=*` needs a bbox filter |

Room POIs from the raw API have `kind: "room"` and **Polygon** geometry (the
search endpoint returns a Point). Compute a centroid before plotting markers.

### SDK data methods (v2.2.5, confirmed by grepping the bundle)

`Mazemap.Data.getCampus`, `getBuildingsByCampusId`, `getFloorsByCampusId`,
`getPoiTypesForCampusId`, `getPoisByTypeIdAndCampusIdAsGeoJSON` (100 per call;
a `...WithPagination` variant exists), `getPoi`, `getPois`. The SDK JS/CSS at
`https://api.mazemap.com/js/v2.2.5/` loads fine (the `/js/` directory index is
403, so use https://api.mazemap.com/js/latest/docs/ to check versions).
## Known data facts

- Campus collection tag: `unimelb`. Parkville `campusId`: `200`.
- Parkville map centre — `{ lng: 144.962, lat: -37.799 }`.
- Data model: **campus → buildings → floors → POIs (rooms)**. A room POI has a
  `title`, a `floorId` (→ building via the floor), `geometry`, and sometimes a
  category and a local identifier.
- Request `srid=4326` for lat/lng geometry where applicable.

### Example POIs by type (for the room-type diagnostic)

| Type | Local identifier |
|---|---|
| Flexible learning space | `PAR;174;4;428` |
| Flexible learning space | `PAR;160;2;213` |
| Tutorial room | `PAR;160;0;G50` |
| Lecture room (not a hall) | `PAR;148A;3;353` |

(Note: 160 appears twice — a same-building contrast between a flexible learning
space and a tutorial room.) Grab a couple of negatives too (an office, a toilet)
when running the diagnostic.

## Room types: what the signal is (RESOLVED) and what it can't do

**The signal is the POI type list**: `types[].poiTypeId` on raw POIs, `typeIds[]`
on search results. IDs are stable across both. Verified IDs and Parkville counts
(2026-09-14):

| poiTypeId | Name | Count | Use? |
|---|---|---|---|
| 4284 | Lecture Theatre | 68 (60 after the size filter) | yes |
| 4671 | Flexible Learning Space | 245 | yes |
| 54076 | Collaborative Learning Space | 53 | yes (not in `/poitypes/` list — keep ID hardcoded as fallback) |
| 45199 | Specialist Teaching | 48 | maybe (labs/studios) |
| 45085 | Informal Learning Space | 320 | maybe (study spots, not bookable rooms) |
| 2638 | Study Space | 12 | maybe |
| 3496 | Study Sanctuary | 26 | maybe |
| 4908 | listed as "School Staff Tearoom" but search shows "Student Lounge"/"Quiet Study" | 154 | no — ambiguous |
| 4893 | Meeting Room | — | no |

Examples check out: `PAR;174;4;428` and `PAR;160;2;213` are both type 4671.

**What the signal cannot do: tutorial rooms.** There is no "Tutorial Room" type
anywhere in MazeMap's vocabulary for this campus, and zero POI titles contain the
word "tutorial". `PAR;160;0;G50` (the tutorial-room example) has `types: []` and
title `G50`. `PAR;148A;3;353` (the lecture-room example) has `types: []` and a
`null` title. In building 160, 167 of 223 room POIs are untyped, including named
theatres ("Russell Love Theatre (M01)", "Evan Williams Theatrette"). So:

- Lecture theatres + flexible/collaborative learning spaces: **fully solvable
  from MazeMap** by type ID. This is what `index.html` does today.
- Tutorial rooms and untyped seminar rooms: **not identifiable from MazeMap
  alone.** The identifier has no type info. The only routes are (a) drop tutorial
  rooms from scope, or (b) a secondary source such as UniMelb's published room /
  timetable data, matched on the `<building>;<floor>;<room>` code. (b) is scope
  expansion and needs a decision before anyone starts it.
## Known gaps (as of 2026-09-14, after the rewrite)

Fixed in the rewrite: search-endpoint 100-row cap, hardcoded type IDs (now
name-resolved with fallback), no caching, list gated on map load, z-level parsed
from the identifier, `innerHTML` with `<em>` tags, Polygon vs Point geometry.

Still open:

1. **Tutorial rooms cannot be delivered from MazeMap** (see the section above).
   The building-level "other teaching rooms" pass catches untagged theatres and
   seminar rooms whose title contains a teaching word (`TEACHING_WORDS` in
   `index.html`; calibrated 2026-09-14 against all 91 untagged-but-named rooms
   on campus: 22 kept, all genuine, 69 dropped, none teaching). A tutorial room
   titled only "G50" is still indistinguishable from an office. Needs a scope decision: drop, or
   add a secondary source (UniMelb timetable/room data) matched on
   `<building>;<floor>;<room>`.
2. **Per-building vs per-type fetching.** Measured 2026-09-14: one building is
   250–580 KB and 2–8 s; the three per-type fetches total ~540 KB in ~3 s and
   cover the whole campus. So per-type stays the startup path; per-building is
   on-demand only. Don't "optimise" this back to per-building at startup.
3. **No end-to-end browser run has been recorded.** Headless Chrome on the dev
   Mac has no WebGL and hangs, so the rewrite is verified by (a) `curl` against
   every endpoint, and (b) a Node test that executes the page's data functions
   against the live API. Someone should open `index.html` in a real browser once
   and confirm the map renders and the counts appear.
4. **Type 4908 is mislabelled** in the campus type list ("School Staff Tearoom")
   while search shows "Student Lounge"/"Quiet Study" for the same ID. Excluded
   until that's understood.
5. **Building numbers for POIs without an identifier** fall back to parsing
   `(BUILDING nnn)` from `buildingName`; anything else lands in a "?" bucket.

## Constraints / good practices

- IDs (building, POI) are internal and may change — resolve them at runtime, never
  hardcode. `campusId 200` is the one shortcut; re-verify it via the SDK's campus
  lookup if anything looks off.
- Cache responses (the data rarely changes); don't hammer the API.
- Personal use only — don't republish MazeMap's data.

## Documentation convention

When this file or README.md is substantially revised, keep the previous version
at the bottom under "Appendix — <file> as of <date>" (headings demoted one level)
so older reasoning stays readable. Trim appendices if this file gets so long it
bloats every session's context.

## Form factor

Leaning toward a **single-page web app** (HTML/JS) built on the MazeMap SDK, since
the SDK is browser-only and handles auth. A Python pull script against the raw API is
now feasible (no auth as of 2026-09-14) but unnecessary: the page fetches live and
caches in the browser. See `SETUP.md` for how a non-technical user runs it.

---

## Appendix — CLAUDE.md as of 23 June 2026

> This file is the persistent brief for Claude Code sessions on this project.
> Claude Code reads it automatically at the start of every session. Keep it
> updated as findings land — especially once the room-type signal is identified
> (see "The open problem" below).

### What this project is

A personal web tool to find learning spaces — **tutorial rooms, lecture
theatres, and "flexible learning spaces"** — organised **by building** at the
University of Melbourne (Parkville). Primary use case: quickly finding a study
spot by seeing what rooms exist in a given building. Personal use only; don't
republish MazeMap's data.

Treat this as a ~1–2 day project. Keep solutions proportionate.

### Where we are right now

- **Parkville `campusId` = 200.** (Re-verifiable at runtime via the SDK; see below.)
- **Room identifiers follow the pattern `PAR;<building>;<floor>;<room>`** — e.g.
  `PAR;160;0;G50` is Parkville, building 160, ground floor, room G50. This gives
  us building grouping essentially for free by parsing the identifier.
- **BLOCKER (resolved by decision below):** the raw MazeMap HTTP Data API
  (`https://api.mazemap.com/api/...`) is now auth-gated. Cold requests — and even
  `fetch(..., {credentials:'include'})` fired from inside the signed-in app page —
  return `401 Unauthorized: "MM_AUTH_SESSION_ID cookie was not recognized"`. The
  app authenticates its data calls with a short-lived **token** fetched at startup,
  not a simple cookie. Hand-replicating that handshake is out of scope.
- **DECISION: build on MazeMap's official JavaScript SDK** (the same machinery the
  app uses — it does the token handshake automatically). Do **not** try to hit the
  raw HTTP endpoints directly. The SDK is Mapbox-GL-based (confirmed: the live app
  throws `mapbox-gl.js` warnings), so this is the MazeMap v2 JS API.

### Known data facts

- Campus collection tag: `unimelb`. Parkville `campusId`: `200`.
- Parkville map centre — `{ lng: 144.962, lat: -37.799 }`.
- Data model: **campus → buildings → floors → POIs (rooms)**. A room POI has a
  `title`, a `floorId` (→ building via the floor), `geometry`, and sometimes a
  category and a local identifier.
- Request `srid=4326` for lat/lng geometry where applicable.

#### Example POIs by type (for the room-type diagnostic)

| Type | Local identifier |
|---|---|
| Flexible learning space | `PAR;174;4;428` |
| Flexible learning space | `PAR;160;2;213` |
| Tutorial room | `PAR;160;0;G50` |
| Lecture room (not a hall) | `PAR;148A;3;353` |

(Note: 160 appears twice — a same-building contrast between a flexible learning
space and a tutorial room.) Grab a couple of negatives too (an office, a toilet)
when running the diagnostic.

### The open problem: identifying room types

Tutorial rooms / lecture theatres / flexible learning spaces are **not** exposed
as a clean filterable POI category in the app. The identifier pattern gives us
building/floor/room but **not** type. We need the field that distinguishes a
learning space from an office/toilet. Plan:

1. Using the SDK, fetch the example POIs above (plus negatives) and log their full
   JSON.
2. Compare fields across types. Look for a category id, a `type` field, or a
   naming/title pattern that separates "want" from "don't want".
3. That signal becomes the filter applied across all POIs.
4. **Fallback:** if no clean field exists, the `PAR;b;f;r` identifier won't save
   us (it has no type info), so consider a secondary source — e.g. UniMelb's own
   published room/timetable data — to tag room types. Flag this before pursuing;
   it's scope expansion.

**When you find the signal, record it in this file.**

### First tasks for Claude Code

1. Open `index.html` and get the MazeMap SDK loading and the Parkville map
   rendering — this confirms the SDK loads and self-authenticates. **If the map
   doesn't appear, fix #1 is the SDK version string** in the `<script>`/`<link>`
   tags — check the current version at https://api.mazemap.com/js/.
2. The scaffold logs the SDK's actual data-method names to the console and an
   on-page log. Use that to confirm the real method names (the scaffold's calls
   are best-effort guesses from older docs and will likely need correcting).
3. Run the room-type diagnostic with the example POIs; log full JSON; find the
   distinguishing field.
4. Then build the real thing: fetch POIs for campus 200, group by building (parse
   the identifier), filter to learning spaces, render a browsable list + map.

### Constraints / good practices

- IDs (building, POI) are internal and may change — resolve them at runtime, never
  hardcode. `campusId 200` is the one shortcut; re-verify it via the SDK's campus
  lookup if anything looks off.
- Cache responses (the data rarely changes); don't hammer the API.
- Personal use only — don't republish MazeMap's data.

### Form factor

Leaning toward a **single-page web app** (HTML/JS) built on the MazeMap SDK, since
the SDK is browser-only and handles auth. A pure Python pull script against the raw
API is impractical now because of the token auth — avoid unless that handshake gets
reverse-engineered, which is out of scope.
