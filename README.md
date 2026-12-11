# Entur Departures

A Pebble smartwatch app that shows the next public-transport departures for a set
of predefined **journeys** — where the travel **direction is chosen automatically
from your GPS location**. Standing near Oslo S shows *Oslo S → Ski* trains;
standing near Ski shows *Ski → Oslo S*. Powered by [Entur](https://entur.no)'s
open real-time APIs for Norway.

Built for **Pebble Time 2 (emery)**.

![journeys list](docs/screenshot-list.png) ![departure board](docs/screenshot-board.png)

## Features

- **Predefined journeys** — each is a fixed pair of stops (e.g. Oslo S ↔ Ski).
- **Automatic direction** — the phone's location picks the nearer stop as the
  origin, so you always see departures the way you're actually travelling.
- **Live departures** with realtime-adjusted times and a minutes-until countdown.
- **Boarding and arrival track** for each departure — `Spor 3 > 18` means board
  at track 3 and arrive at track 18 (`Pl.` instead of `Spor` for bus/tram). Seeing
  the arrival track is what lets you pick between two trains leaving at nearly
  the same time when some platforms are easier to reach than others.
- **Big text mode, per journey** — a toggle in the phone settings switches that
  journey's board to a large, glanceable layout: countdown in 42px, track in
  bold underneath, clock and line code small below. About two departures fit on
  screen instead of three. Set it on the journeys you ride a bike to and leave it
  off for the ones where you can stop and read properly.
- **Bike-friendly trains, per journey** — a second toggle puts a bike symbol
  on departures that are easy to roll a bike on and off: step-free doors and an
  open multi-purpose area rather than steps and a cramped vestibule. See
  [Bike-friendly trains](#bike-friendly-trains).
- **How full the train is** — a small gauge on each departure, from one green
  block (plenty of seats) to four red ones (full), straight from Entur's
  occupancy data. See [Capacity](#capacity).
- **Preferred tracks** — tracks you would rather use at a station are drawn in a
  box, `Spor [16] > 1`, for boarding and arrival alike. The default is Oslo S
  tracks 13–19, which you can reach from the street without going through the
  station. See [Preferred tracks](#preferred-tracks).
- **Phone-configurable** via a Clay settings page — no rebuild to change journeys.

## How it works

All network and geo work happens on the phone in PebbleKit JS; the watch is a thin
display layer driven by AppMessage.

```
Watch (C, MenuLayer)  ⇄  AppMessage  ⇄  Phone (PebbleKit JS)  ⇄  Entur APIs
  journeys list                            geocode stop names → NSR ids
  departure board                          GPS → nearest stop = origin
                                           JourneyPlanner v3 `trip` query
```

- **`src/c/main.c`** — two windows: a `MenuLayer` of journeys and a departure
  board, the latter drawn either with the default cell or a custom large-text
  cell. Parses compact strings from the phone; persists the last list for an
  instant cold-launch.
- **`src/pkjs/index.js`** — reads Clay settings, geocodes stop names to
  `NSR:StopPlace` ids (cached in `localStorage`), gets GPS, picks direction by
  haversine distance, and queries the Entur JourneyPlanner v3 `trip` endpoint.
- **`src/pkjs/config.js`** — the Clay configuration page (4 journey slots each
  with big-text and bike toggles, the bike-friendly train list,
  departures-to-show, Entur client name).

### Staying fast

Entur answers a trip query in ~200 ms, so anything slower than that was our own
doing. Three things keep the board quick:

- **The GPS is almost never on the critical path.** The last fix is persisted
  with its timestamp. A fix under 5 minutes old is used straight away and
  refreshed in the background. An older one is usually from the last time the
  app was open, perhaps at the other end of the journey, so opening a board then
  waits at most 3 s for a fresh fix before falling back to it. Waiting for GPS
  unconditionally used to cost up to 15 s per open.
- **A new fix corrects what's on screen.** When a fix flips a journey's
  direction, the menu is sent again and the open board is re-fetched the right
  way round. A fetch that was in flight when the direction changed is discarded
  and repeated.
- **Boards are prefetched at launch.** Phone-side JS only runs while the app is
  in the foreground, so opening the app is exactly the moment to warm every
  journey's board. Departure times are cached as ISO timestamps and re-rendered
  on send, so a cached board shows correct countdowns rather than stale ones.
- **Every request has a watchdog.** The phone can go quiet for reasons the watch
  cannot see — JS not up yet, a busy outbox, a geolocation callback that fires
  neither success nor error. Requests are retried up to 3 times, 5 s apart, and
  then fail to a `SELECT to retry` row instead of spinning forever.

### Entur APIs

Open under [NLOD](https://data.norge.no/nlod/en/2.0) — **no API key**. The only
requirement is an `ET-Client-Name: <company>-<application>` header on every request.

- JourneyPlanner v3 GraphQL — `https://api.entur.io/journey-planner/v3/graphql`
- Geocoder — `https://api.entur.io/geocoder/v1/autocomplete`

Set your own client name in the app's phone settings.

## Build & install

Requires the modern Pebble toolchain (`pebble-tool` + SDK). See
[developer.repebble.com](https://developer.repebble.com/sdk/).

```bash
pebble build

# emulator
pebble install --emulator emery

# real watch (phone developer connection)
pebble install --phone <phone-ip>
```

## Configure

Open the Pebble phone app → **Entur Departures** → settings (gear), then fill in
up to four journeys. Type a stop **name** (e.g. `Oslo S`, `Nydalen`) — it's
geocoded on save — or paste an exact `NSR:StopPlace:XXXXX` id if a name is
ambiguous. Ships with a default **Oslo–Ski** journey so it works out of the box.

Each journey has its own **Big text** toggle for the glanceable board and its
own **Mark bike-friendly trains** toggle.

## Bike-friendly trains

![bike symbols](docs/screenshot-bike.png) ![bike symbols, big text](docs/screenshot-bike-big.png)

Entur's journey planner has no rolling-stock data (`bikesAllowed` is
`noInformation` for every Vy departure), so "bike-friendly" is a list you
control in settings: line codes and/or train numbers, comma separated. A
departure is marked when its line code (`R21`) or train number (`1107`) is in the
list.

The default, **`R21, R22, R23`**, is chosen for Oslo S ↔ Ski:

| Line | Route | Usual train | Bikes |
|------|-------|-------------|-------|
| R21 | Stabekk–Oslo S–Moss | Type 75 (Stadler Flirt) | Step-free doors, multi-purpose area — easy |
| R22 | Skøyen–Oslo S–Mysen/Rakkestad | Type 75 | Easy |
| R23 | Stabekk–Oslo S–Ski(–Moss) | Type 75 | Easy |
| RE20 | Oslo S–Halden–Göteborg | Type 74 (Flirt), rush-hour extras Type 73B | Usually step-free, but a 73B has steps and a small bike room behind the cab; Vy recommends reserving a bike space |

RE20 is left out because a given departure could be either. If you learn which
RE20 train numbers reliably run Type 74, add them by number (e.g. `R21, R22,
R23, 105, 107`). The same list works for any other journey — put in whichever
lines suit bikes there.

## Capacity

![capacity gauge](docs/screenshot-capacity.png) ![capacity gauge, big text](docs/screenshot-capacity-big.png)

Each departure carries Entur's `occupancyStatus` for the stop you board at, which
operators such as Vy fill from forecasts and live passenger counts. The watch
folds it into four levels:

| Gauge | Colour | Entur status |
|---|---|---|
| 1 block | green | `empty`, `manySeatsAvailable` (more than about half the seats free) |
| 2 blocks | yellow | `fewSeatsAvailable` |
| 3 blocks | orange | `standingRoomOnly` |
| 4 blocks | red | `crushedStandingRoomOnly`, `full`, `notAcceptingPassengers` |

Departures with `noData` show no gauge. The number of filled blocks carries the
level on its own, so it also reads on the highlighted row. The colours are the
most saturated ones in the palette, since the Time 2 screen mutes them. In big
text mode the gauge sits next to the clock time on the third line.

## Preferred tracks

![preferred tracks](docs/screenshot-preferred-tracks.png) ![preferred tracks, big text](docs/screenshot-preferred-tracks-big.png)

Some tracks are simply better to use than others. At Oslo S, tracks 13–19 can be
reached from outside, so with a bike you never have to go into the station
building. When two trains leave close together, the one from a preferred track
is the one to take.

The **Preferred tracks** setting lists them per station:

```
Oslo S: 13-19; Ski stasjon: 1, 2
```

- One entry per station, `Station: tracks`, separated by `;`.
- The station is the name shown in the board's header (`Ski stasjon`, not `Ski`),
  case-insensitive, or an `NSR:StopPlace:…` id if the name is ambiguous.
- Tracks are Entur quay codes: numbers, ranges like `13-19`, or letters for bus
  platforms (`A, B`).
- It applies to both ends: a preferred boarding track at the origin and a
  preferred arrival track at the destination are both boxed.
- Empty the field to turn it off.

The phone sends a preferred track in brackets (`Spor [16] > 1`), and the watch
draws it as an inverted box, white on the highlighted row. Since the watch
draws the subtitle itself to do this, it uses the same font and position as
the system menu cell, checked pixel for pixel in the emulator.

## Navigation

| Screen | UP / DOWN | SELECT | BACK |
|--------|-----------|--------|------|
| Journeys list | scroll | open board | exit |
| Departure board | scroll | reload departures | back to list |

**Long-press SELECT** on either screen forces a brand-new, high-accuracy GPS fix
and reloads, with a short vibration to confirm. Use it if the direction is ever
wrong. The list header shows *Updating…* while it works. With no GPS fix at all,
the list says `No GPS → Ski` and assumes the direction the journey was entered in.

Left alone for a minute, with no button pressed, the app closes and the watch
face is back. A new departure list from the phone does not count as a press.

## License

[The Unlicense](LICENSE). This is public domain, so do whatever you like with it.
