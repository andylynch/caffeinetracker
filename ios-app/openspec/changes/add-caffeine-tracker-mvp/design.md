## Context
Single-user, on-device. Widgets and intents must log without launching the app, so storage is shared via an App Group.

## Decisions
- **SwiftData in an App Group container** so app, widget and intents share one store.
- **Decay model**: exponential, `level = sum(mg * 0.5^(hours_since/halfLife))`, default half-life 5h, user adjustable. Optional short absorption ramp (~30 min) as in the HA coordinator.
- **Health is write-only in v1.** Each Log stores its `HKQuantitySample` UUID so delete/undo removes it.
- **Logging is one code path** (`LogService.log(drink:count:at:)`) used by UI, widget button intents and Siri.
- **Alternatives rejected**: CloudKit sync (v2); reading Health caffeine (double counting).

## Risks
- Health permission denied -> app still works locally; show a quiet banner.
- Widget refresh limits -> use timelines at decay checkpoints, not per-minute.
