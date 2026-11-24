# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Gym Tracker is a single-page workout logger that runs entirely in the browser — no backend, no build step, no package manager, no tests. The whole app lives in `index.html`. UI text, identifiers, and the README are currently in Spanish; the goal is a bilingual (English/Spanish, user-selectable) UI. English labels such as the Push/Pull/Legs/Abs routine tags are deliberate. Product context (users, phone-at-the-gym usage, principles) is in `PRODUCT.md`.

## Running

Open `index.html` directly in a browser, or serve the folder (e.g. `python3 -m http.server`) and visit it. Changes are picked up on reload. There is no lint or test tooling.

## Architecture

`index.html` loads everything from CDNs at runtime:
- React 18 + ReactDOM (UMD globals) and `@babel/standalone`, which transpiles the `<script type="text/babel">` block in the browser. JSX is written inline; there are no imports/modules.
- Tailwind via the Play CDN, configured with `tailwind.config = {...}` in a script placed *after* the CDN script (set it earlier and the CDN overwrites it, silently dropping every `gym-*` class). Custom colors (`gym-bg`, `gym-surface`, `gym-card`, `gym-accent`, `gym-push`, `gym-pull`, `gym-legs`, `gym-abs`, `gym-border`) are defined there.

The app is one large `GymTracker` function component holding all state with `useState` and all helpers as inner closures. Views are switched by `vistaActiva` (`registro`, `progresion`, `volumen`, `estadisticas`, `ajustes`) and rendered as conditional blocks in the same JSX tree. Charts are hand-drawn inline SVG (no chart library).

Theming: light/dark is a `temaOscuro` boolean; class-name variables (`bgPrimary`, `textPrimary`, `border`, …) are derived from it and interpolated into `className`s. Use those variables (or the same ternary pattern) when adding UI so both themes work.

Home-screen install: `manifest.webmanifest` (Android) and the `apple-*` tags in `<head>` (iOS) point at `icons/`. `icons/icon.svg` is the source; the PNGs (`icon-192`, `icon-512`, `apple-touch-icon` 180) are renders of it, so re-export them whenever the SVG changes. Paths are relative because the site is served from `/gym-tracker/` on GitHub Pages.

### Data model and persistence

Three `localStorage` keys, each synced by its own `useEffect`:
- `gymTrackerDias` — the routine template: `{ [diaKey]: { nombre, ejercicios: string[], seriesReps?: { [ejercicio]: { series, reps } } } }`. `diasDefault` is the fallback.
- `gymTrackerData` — logged sets: `{ [diaKey]: Array<{ id, sessionId, fecha (YYYY-MM-DD), ejercicio, series, reps, peso, rir }> }`. A "session" is the group of records sharing a `sessionId` (see `agruparPorSesion`).
- `gymTrackerTema` — `'oscuro'` | `'claro'`.

Day keys come from `crearClaveDia`: the first word of the day name is mapped to an accent-free Spanish weekday (`miercoles`, `sabado`, …), otherwise slugified. `obtenerDiaActualKey` selects today's weekday on load. Day colors come from `coloresDias` by key, falling back to keyword matching on the name (push/pull/pierna/abs) in `obtenerColorDia`.

### CSV import/export

The CSV formats are documented in `README.md` and must stay in sync with the code:
- Routine import (`importarRutina`): `Día,Ejercicio,Series,Reps` — replaces `dias`. Series/Reps are stored in `seriesReps` and used as defaults by `agregarSesionCompleta` (the README describes them as informational only).
- History import (`importarRegistros`): `Día,Fecha,Ejercicio,Series,Reps,Peso,RIR` — appends to `registros`, grouping rows by day + date into sessions, and creating missing days.
- Export (`exportarCSV`) writes the history format to `registro_entrenamiento.csv`.
