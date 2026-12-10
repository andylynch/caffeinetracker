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
- Nerd Mode "assistant" and "priors": see specs/nerd-mode. Assumed: (a) a Bayesian prior on personal half-life, and (b) an optional Q&A assistant. Confirm.
- If the assistant calls a hosted model, only aggregated numbers leave the device, only with explicit opt-in.
