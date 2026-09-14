# Excavate — UniMelb Room Finder

A single web page with an interactive map for finding learning spaces —
**lecture theatres, flexible learning spaces and collaborative learning spaces** —
organised **by building** at the University of Melbourne, Parkville. Primary use
case: quickly finding a study spot by seeing what rooms exist in a given building.

Personal use only. The data comes live from MazeMap and is not redistributed.

## Status (14 September 2026)

Working. Open `index.html` in a browser and it loads the map and a building-by-
building room list. **Non-technical users: read [SETUP.md](SETUP.md).**

What it does:

- Loads every room tagged as a Lecture Theatre, Flexible Learning Space or
  Collaborative Learning Space on the Parkville campus (about 370 rooms across
  60-odd buildings) in three requests, then groups them by building code.
- When you expand a building, fetches that building's full room list once and
  adds any **other teaching rooms** MazeMap left untagged (e.g. "Russell Love
  Theatre"). Only titles containing a teaching word (seminar, lecture, theatre,
  learning, tutorial, classroom, teaching, studio, auditorium, study) are kept,
  so cleaners' rooms and kitchenettes stay out.
- Drops "lecture theatres" no bigger than the median learning space (about
  51 m²). MazeMap tags a handful of cupboards and plant rooms that way; the
  size rule removes 8 of 68 and keeps every real theatre.
- On the map, rooms on the floor you are viewing are solid dots; rooms on other
  floors are shown at half opacity with their floor label (L2, G, B1) inside.
- Caches everything in the browser for a week. The "refresh data" button clears it.
- Works without the map: if the map library fails to load, the list still does.

What it does not do:

- **Tutorial rooms.** MazeMap has no tutorial-room type and no room titles use
  the word. They can't be identified from MazeMap alone; see CLAUDE.md. An attempt
  in this version has been made to include all tutorial rooms, however, this is
  rudimentary and does not include all "tutorial rooms".
- Room availability or booking.
- Campuses other than Parkville.

## How it works

Everything runs in the browser against MazeMap's HTTP Data API
(`https://api.mazemap.com`), which needs no authentication and allows browser
requests from a local file or localhost. The MazeMap JavaScript SDK is used only
to draw the map.

- Types are resolved by name from `/api/campus/200/poitypes/` at startup, with
  hardcoded IDs as a fallback (one wanted type is missing from that list).
- Rooms of a type: `/api/campus/200/pois/?typeid=<id>&srid=4326` — all of them,
  no 100-row cap. Rooms in a building: `/api/campus/200/pois/?buildingid=<id>`.
- Building grouping comes from the room identifier `PAR;<building>;<floor>;<room>`.
  Map floor levels use the POI's own `z`, not the identifier.

## Files

- `index.html` — the whole app.
- `SETUP.md` — plain-language instructions for running it, for anyone.
- `CLAUDE.md` — engineering brief: verified endpoints, the room-type signal,
  open gaps. Older versions of both docs are appended at the bottom of each file.

---

## Appendix — README as of 22 June 2026

# Excavate — UniMelb Room Finder

A web interface with an interactive map (based on MazeMap data) for finding learning
spaces — specifically **tutorial rooms** and **lecture halls/theatres** — organised
**by building** at the University of Melbourne. Primary use case: quickly finding a
study spot by seeing what rooms exist in a given building.

### Status

Planning stage — no code yet. Form factor and tech stack are still open (see
Open questions).

### Data source: MazeMap Data API

All room/building data comes from MazeMap's public Data API
(base: `https://api.mazemap.com`) — the same API the MazeMap app itself uses, so no
scraping or computer vision is needed.

- UniMelb campus collection tag: `unimelb`. Main campus is Parkville. Each campus has
  a numeric `campusId`.
- Data model: **campus → buildings → floors → POIs**. A room is a POI with a `title`,
  a `floorId` (linking it to a building via the floor), and sometimes a category and a
  local identifier (e.g. `G301-211`).
- Always request `srid=4326` for lat/lng geometry.

#### Key endpoints

- Buildings + floors: `…/api/buildings/?campusid={id}&srid=4326`
- POI by id: `…/api/pois/{poiId}/?srid=4326`
- POI by local identifier: `…/api/pois/?identifier={code}&campuscollectiontag=unimelb`
- POIs by category + campus (cleanest path *if* room types turn out to be tagged)
- The autocomplete/search endpoint used by the app's search box

### The core challenge: identifying room types

Tutorial rooms, lecture theatres, and "flexible learning spaces" are **not** exposed
as a clean filterable POI category in the app. Before building any filter, run this
diagnostic:

1. Open a known room of each type in MazeMap; grab its POI id from the share URL
   (the `sharepoi=` value).
2. Fetch each POI's JSON and compare the fields across types.
3. Find the field that distinguishes a tutorial room / lecture theatre from an
   office / toilet / etc. — could be a category id, a type field, or a naming
   pattern.
4. That signal becomes the filter applied across all POIs. Fall back to UniMelb's
   systematic room-code pattern if no clean field exists.

### Constraints / good practices

- IDs (building, POI) are internal and may change — resolve them at runtime, never
  hardcode.
- Cache API responses (the data rarely changes); don't hammer the API.
- Personal use only — don't republish MazeMap's data.
- Auto-discover `campusId` and the category list rather than hardcoding them.

### Open questions

- Form factor: single HTML page vs. Python pull script vs. both.
- Map rendering approach: embed the MazeMap JS API vs. draw building outlines from
  the GeoJSON geometries.
- Exact room-type identification signal (pending the diagnostic fetch above).
- Room types to include beyond tutorial rooms + lecture theatres.
- Whether to show live room availability/booking (out of scope for now).
- Campuses beyond Parkville.

Scope: a ~1–2 day project — keep solutions proportionate.
