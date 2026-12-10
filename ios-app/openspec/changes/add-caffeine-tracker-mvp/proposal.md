## Why
People who drink several coffees a day have no fast, fun way to see their caffeine. Existing apps are database-driven and slow to log. We want one tap per drink, a board of *my* drinks, and a live level tied to bedtime.

## What Changes
- Pinterest-style masonry board of favourite drinks (icons by default, optional own photos) with tap-to-log and per-day tally badges ("13 espressos, 2 flat whites")
- Live caffeine level using a half-life decay model, plus "under X mg by <time>" sleep cutoff
- Standalone app. Apple Health is required: dietary caffeine is written to it
- Home/Lock Screen widgets and Siri / Shortcuts logging via App Intents
- A few playful insight cards
- Optional gentle nudges (e.g. a friendly "last coffee by 2pm" note)
- Optional on-device Nerd Mode for tuning the model and seeing how numbers are calculated, plus an optional bridge to the user's own Home Assistant

## Impact
- New capabilities: drink-board, caffeine-level, health-sync, quick-log, insights, nudges, nerd-mode, ha-bridge
- New code: iOS app + widget extension (new `ios-app/` directory, separate from the HA integration)
- Non-goals (v1): social, barcode scan, coffee-shop lookup, Watch app, iCloud sync (v2)
