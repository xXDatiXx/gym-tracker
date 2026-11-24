# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

The owner and a small circle of friends and gym partners who open the same page. Each person keeps their own data in their own browser. The main job is logging a strength session (sets, reps, kg, RIR per exercise) on a phone at the gym, between sets, often one-handed and in a hurry, then checking progress over time.

## Product Purpose

A zero-setup workout logger: open the page, pick today's day of the routine, add the session, fill in the numbers. Success means logging a set takes seconds and doesn't interrupt rest periods, and progress (weight per exercise, volume per day, streaks, estimated 1RM) is visible without exporting anything.

## Positioning

No account, no backend, no install: a single page whose data never leaves the browser. Routines and history move in and out as plain CSV, so the user owns their data and can edit it in any spreadsheet.

## Operating Context

- Used mostly on a phone in the gym, during rest between sets.
- Routines are organized by training day (by weekday, or custom names like "Día 1 - Push") and tagged by type: Push, Pull, Legs, Abs.
- Backups and sharing a routine with friends happen through CSV export/import (formats documented in README.md).

## Capabilities and Constraints

- Views: Registro (log sessions), Progresión (weight per exercise), Volumen (volume per day), Estadísticas (streak, weekly average, 1RM via Epley, RIR average), Ajustes (edit each day's exercises).
- Data lives only in `localStorage`; clearing site data deletes it. CSV is the only backup path.
- Single `index.html`, React + Babel + Tailwind loaded from CDNs, no build step.
- Light and dark themes.
- Language: the UI is currently in Spanish; the goal is a bilingual app (English and Spanish, user-selectable). Not built yet.

## Evidence on Hand

No testimonials, user counts, or metrics exist. Do not invent any.

## Product Principles

1. Logging speed at the gym comes first: few taps, large targets, usable one-handed on a phone.
2. The user owns their data: local storage only, CSV in and out, nothing sent to a server.
3. Zero setup: opening the page is the whole onboarding; a default routine works out of the box.
4. Progress should be visible at a glance, not buried in tables.
