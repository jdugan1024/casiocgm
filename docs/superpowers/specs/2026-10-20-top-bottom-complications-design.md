# Top-line weather & bottom-line next-meeting complications

Date: 2026-10-20 · Fork: jdugan1024/casiocgm · Branch: `top-bottom-complications`

## Goal

Replace the two decorative text lines outside the LCD with live data:

- **Top line** (currently "CGM" / "TIME 2" labels, emery y 0..16) becomes a
  configurable complication slot, default **Weather**.
- **Bottom line** (currently the yellow "E-PAPER DISPLAY" banner, emery y
  203..228) becomes a **next meeting** line. Data source is not decided yet;
  this change ships a placeholder plus the plumbing for real data later.

## Top line

One centered line, `FONT_KEY_GOTHIC_14_BOLD` (`f_tiny`), color
`s_color_label_top` (existing setting), across the full width
(`GRect(PX(6), PY(-1), W - PX(12), y_rs1)`), trailing ellipsis.

New setting **Top line** (`topSlot`):

| Value | Option | Rendering | No-data rendering |
|---|---|---|---|
| 0 | Weather (default) | `72°F  H 78  L 55` | `--°F` |
| 1 | Steps | `8432 STEPS` | `0 STEPS` |
| 2 | Heart rate | `72 BPM` | `-- BPM` |
| 3 | Battery | `BAT 84%` | — (always available) |
| 4 | CGM | `123 +3` (value + delta) | CGM status text (e.g. `OLD BG`, `NO URL`) |
| 5 | Date | `20-10` (follows date format setting) | — |
| 6 | None | blank | blank |

Weather "no data" = no `WEATHER_TEMP` received since start (track with a
`s_weather_valid` flag). The `H`/`L` part is omitted if hi/lo were not
received. Unit suffix `F`/`C` follows the new temperature-units setting.

## Bottom line

Yellow, centered, `f_tiny`, same rect as the current banner, trailing ellipsis.

- With meeting data: `HH:MM TITLE` (24 h or 12 h following
  `clock_is_24h_style()`; title upper-cased by the phone side).
- Without data (this release always): `NEXT: --:--`.

Watch side accepts and stores two new keys so only pkjs changes when a source
exists:

- `MEETING_TS` (int, Unix seconds of start; 0 = none)
- `MEETING_TITLE` (string, ≤ 31 chars)

Meetings are not persisted; after a restart the placeholder shows until the
phone sends data. A meeting whose start time is in the past is still shown
(the future source decides what "next" means).

Future data source (out of scope): a private iCal (.ics) URL entered on the
config page, fetched and parsed in pkjs, like Nightscout.

## Weather data (pkjs)

`fetchWeather()` adds `&daily=temperature_2m_max,temperature_2m_min&timezone=auto&forecast_days=1`
to the existing Open-Meteo request and sends `WEATHER_HI` / `WEATHER_LO`
(rounded ints, index 0) alongside `WEATHER_TEMP`. Refresh interval unchanged
(30 min).

Temperature unit comes from a new **Temperature units** setting
(`tempUnits`: 0 = °F default, 1 = °C), no longer from `nsUnits`. Changing it
on the config page triggers an immediate weather refetch. The watch receives
`TEMP_UNITS` only for the suffix; values arrive already converted. This also
affects the existing temperature option in the LCD complication box (values
change, rendering does not).

## Keys

| Key | Int | Direction | Type |
|---|---|---|---|
| `TOP_SLOT` | 41 | config→watch | int 0..6 |
| `TEMP_UNITS` | 42 | config→watch | int 0/1 |
| `WEATHER_HI` | 66 | JS→watch | int |
| `WEATHER_LO` | 67 | JS→watch | int |
| `MEETING_TS` | 68 | JS→watch | int |
| `MEETING_TITLE` | 69 | JS→watch | string |

Added to `main.c` `#define`s, the `K` map in `index.js`, `package.json`
`messageKeys` and the key table in `agents.md`.

## Persistence (watch)

`PersistCfg` must keep its size (a size mismatch resets all settings). New
settings use their own keys, following the `PKEY_SHAKE_DATE` pattern:

- `PKEY_TOP_SLOT` 106 (int, default 0)
- `PKEY_TEMP_UNITS` 107 (int, default 0)

Weather hi/lo and the meeting are not persisted.

## Removals

- Settings and code for `LABEL_TOP_LEFT`, `LABEL_TOP_RIGHT`, `LABEL_BOTTOM`:
  inputs and preview in `docs/config/index.html`, `index.js` send + the
  QUARTZ→CGM migration, `main.c` globals, inbox handling and drawing. Key
  numbers 13–15 are left unused. `PKEY_LABELS` is no longer written or read
  (stale data on existing watches is harmless).
- The "Top label color" setting stays and now colors the top line.

## Config page (`docs/config/index.html`)

- Remove the three label inputs.
- Add `topSlot` select and `tempUnits` select, EN/DE text, with values saved
  in the config fragment like other settings.
- Live preview: top line shows sample text for the chosen slot
  (weather sample `72°F  H 78  L 55` / `22°C  H 25  L 13`); bottom shows
  `NEXT: --:--`.

## Fork identity

So the fork installs next to the store version instead of replacing it:

- New UUID and `displayName` "CasioCGM JD" in `package.json`.
- `showConfiguration` base URL → `https://jdugan1024.github.io/casiocgm/config/`
  (GitHub Pages must be enabled on the fork, source `main` `/docs`).

## Testing

- `pebble build` succeeds without warnings introduced by this change.
- Emery emulator (`pebble install --emulator emery`): screenshot each top-slot
  value, °F and °C, weather missing vs. present, and the meeting placeholder.
  Send fake `MEETING_TS`/`MEETING_TITLE` (e.g. via a temporary pkjs hook or
  `pebble emu-app-config`) to check a long title gets an ellipsis.
- Upgrade check: an install over existing persisted settings keeps colors and
  Nightscout URL.

## Out of scope

Calendar integration, weather icons, a configurable bottom slot.
