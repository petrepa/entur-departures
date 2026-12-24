# Appstore listing

Everything the Pebble appstore asks for, in one place. `pebble publish` (pebble-tool
5.0.30+) prompts for the name, short description, source URL, category and icons
the first time an app is created; the long description, banner and extra
screenshots go in through the web dashboard. The name, category and icons can be
changed there later.

**Published** 2026-09-26 as v1.1.0, latest v1.3.0 on 2026-12-24:
https://apps.rePebble.com/ff1cf685b5ef4dc78a2a840f
(the banner still needs uploading in the dashboard).

## App name

Entur Departures

## Short description

Next departures for your regular journeys in Norway, with the direction picked automatically from where you are.

## Category

`daily`

## Description

(just under the 1,600 character limit)

```
Glance at your wrist, see your next train, and see which way it's going.

Entur Departures shows live public transport departures for up to four journeys you set up on your phone, such as Oslo S – Ski. You don't choose a direction: the app checks which end of the journey you're nearer and shows departures from there. Near Oslo S you get trains to Ski, and near Ski you get trains back.

Each departure shows:
• The realtime departure time and a countdown in minutes
• The line (R21, RE20, bus 31, ...)
• The boarding track and the arrival track ("Spor 12 > 1"), so you can choose between two trains leaving at nearly the same time
• How full the train is, when Entur has the data

Tracks you prefer are shown in a box.

Per-journey options:
• Big text: the countdown is huge and the track is bold, so you can read it at a glance while walking or cycling
• Bike-friendly trains: a bike symbol on departures with step-free doors and room for a bike. You choose which lines or train numbers count, and it defaults to the Type 75 lines on Oslo – Ski.

Works for trains, metro, trams, buses and ferries anywhere in Norway. In settings, type a stop name like "Nydalen" or "Bergen stasjon", or paste an NSR:StopPlace id.

Boards are fetched as soon as the app opens, so they're usually ready before you pick a journey.

Privacy: your location is only used on your phone to decide the direction. It's never sent anywhere. Entur only receives the stops you set up.

Unofficial app, not made or endorsed by Entur. Departure data comes from Entur's open APIs (NLOD licence).

Built for Pebble Time 2.
```

## Release notes (1.3.0)

```
• See how full each train is: a small gauge from one green block (plenty of seats) to four red ones (full), when Entur has the data
• Preferred tracks: tracks you'd rather use are shown in a box. The default is Oslo S 13–19; change it in settings
• The app closes by itself after a minute with no button pressed
• Fixed stop search: "Ski" could find Skien stasjon. If a journey shows the wrong stop, open settings and save again
```

## Release notes (1.2.0)

```
• Direction is now correct when you open the app somewhere new: an old saved location no longer decides it, and the list and board correct themselves as soon as a fresh GPS fix arrives
• Long-press SELECT to force a fresh GPS fix and reload
• "No GPS" is shown instead of a broken arrow symbol when there is no fix
```

## Release notes (1.1.0)

```
First public release.
• Up to four journeys, with the direction picked automatically by GPS
• Live departures with boarding and arrival track
• Big text mode for reading at a glance
• Bike symbol on bike-friendly trains
```

## Keywords

entur, train, tog, departures, avganger, ruter, vy, norway, norge, oslo, public transport, kollektiv, bike, sykkel

## Links

| Field | Value |
|-------|-------|
| Source URL | https://github.com/petrepa/entur-departures (public; not yet set on the store, add it in the dashboard) |
| Website | The same repo URL, or empty |
| Support email | Defaults to the developer account's email |

## Artwork

| Asset | File | Size |
|-------|------|------|
| Large icon | `../icon_144x144.png` | 144×144 |
| Small icon | `../icon_80x80.png` | 80×80 |
| Marketing banner | `banner_720x320.png` | 720×320 |
| Screenshot 1: journeys | `screenshots/emery_1-journeys.png` | 200×228 |
| Screenshot 2: departure board with bikes, capacity and preferred tracks | `screenshots/emery_2-board.png` | 200×228 |
| Screenshot 3: big-text board | `screenshots/emery_3-big-text.png` | 200×228 |
| Screenshot 4: another journey | `screenshots/emery_4-auto-direction.png` | 200×228 |

`python3 store/make_assets.py` regenerates the icons and banner. The banner
uses screenshots 2 and 3.

The screenshots were taken from the emery emulator on **SDK 4.44** against live
Entur data, with demo journeys and a location fixed at Oslo S. The older
SDK 4.9.77 emulator firmware has no `→` glyph and draws it as a box. To retake
them, temporarily set `DEFAULT_JOURNEYS` and `lastLoc` in `src/pkjs/index.js`,
then run:

```
pebble install --emulator emery
pebble screenshot --no-open --emulator emery store/screenshots/<name>.png
```

## To publish

```
pebble login
pebble publish --non-interactive --is-published --no-gif-all-platforms \
  --release-notes "..." --screenshots store/screenshots/emery_*.png
```

Screenshot filenames must start with `<platform>_`; the tool reads the platform from that prefix.

## Checklist before publishing

- [ ] Merge the bike-friendly trains PR. This listing and the screenshots describe it.
- [ ] Decide on the name. "Entur" is another organisation's brand. The
      description says the app is unofficial, but a name like "Departures (Entur
      data)" is safer. Alternatively, ask Entur.
- [ ] Set a unique `ET-Client-Name` for the public build. Entur asks for
      `<company>-<app>`, and the current default `peter-pebble-departures` is
      acceptable.
- [x] Make the repo public.
- [ ] Consider changing `author` in `package.json` (currently "Peter"). It is
      shown as the developer name.
- [ ] Test the Clay settings page on a real phone.
- [x] Upgrade pebble-tool (`uv tool upgrade pebble-tool`). 5.0.16 has no
      `publish` command.
