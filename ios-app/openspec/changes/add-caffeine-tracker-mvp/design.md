## Context
Single-user, on-device. Widgets and intents must log without launching the app, so storage is shared via an App Group.

## Decisions
- **SwiftData in an App Group container** so app, widget and intents share one store.
- **Decay model**: exponential, `level = sum(mg * 0.5^(hours_since/halfLife))`, default half-life 5h, user adjustable. Optional short absorption ramp (~30 min) as in the HA coordinator.
- **Health is required and write-only in v1** (standalone, no other backend). Each Log stores its `HKQuantitySample` UUID so delete/undo removes it.
- **Logging is one code path** (`LogService.log(drink:count:at:)`) used by UI, widget button intents and Siri.
- **Alternatives rejected**: CloudKit sync (v2); reading Health caffeine (double counting).

## Risks
- Health permission denied -> logging pauses with a clear Settings prompt (by design: Health is the record).
- Widget refresh limits -> use timelines at decay checkpoints, not per-minute.

## Open Questions
- "Prior": assumed to mean a Bayesian prior on personal half-life (see specs/nerd-mode). Confirm.
- No assistant, hosted model or network calls: the app is fully standalone and on-device.

## Home Assistant bridge
- Calls HA REST `POST /api/services/caffeine_tracker/log_consumption` (and remove services) using the existing integration in this repo; no changes to the integration are expected.
- Token in Keychain; user-supplied URL; HTTPS only (App Transport Security left at default, no exceptions). A local HTTPS URL with a trusted certificate still needs the iOS local-network permission.
- Outbox table with retry; mirrored event IDs stored on Log for targeted removal.
- App remains fully standalone: with the bridge off there are no network calls.
