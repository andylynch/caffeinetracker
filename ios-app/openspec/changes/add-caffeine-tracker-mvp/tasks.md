## 1. Foundation
- [ ] 1.1 Xcode project, app + widget targets, App Group
- [ ] 1.2 SwiftData models: Drink, Log, Settings
- [ ] 1.3 Seed presets (espresso, flat white, filter, cold brew, tea, cola, energy drink)
- [ ] 1.4 `LogService` with undo

## 2. Caffeine level
- [ ] 2.1 Pure decay function + unit tests
- [ ] 2.2 Sleep cutoff time calculation + tests
- [ ] 2.3 Level header view

## 3. Drink board
- [ ] 3.1 Masonry grid with photo/icon cards
- [ ] 3.2 Tap to log, long-press for size/time
- [ ] 3.3 Tally badges + undo
- [ ] 3.4 Add/edit custom drink, favourites ordering
- [ ] 3.5 Built-in icon set + optional photo picker/crop

## 4. Health
- [ ] 4.1 Onboarding Health gate + revoked-access state
- [ ] 4.2 Write/delete dietaryCaffeine samples

## 5. Widgets and Siri
- [ ] 5.1 Home widget: level + 3 favourite log buttons (interactive)
- [ ] 5.2 Lock Screen widget
- [ ] 5.3 `LogDrinkIntent`, App Shortcuts phrases

## 6. Insights
- [ ] 6.1 Espresso-equivalents, peak hour, streak, weekly label
- [ ] 6.2 Single swipeable insight card

## 7. Nudges (optional)
- [ ] 7.1 Settings: nudge opt-in, tone, quiet hours
- [ ] 7.2 Local notification for the sleep cutoff
- [ ] 7.3 Friendly in-app note when nearing the cutoff

## 8. Nerd Mode (optional)
- [ ] 8.1 Settings toggle + advanced model parameters
- [ ] 8.2 Prior-based personal half-life estimate + tests
- [ ] 8.3 Decay curve chart and model explainer
- [ ] 8.4 "Explain this number" panels

## 9. Home Assistant bridge (Nerd Mode)
- [ ] 9.1 Settings: URL, token (Keychain), test connection, device picker
- [ ] 9.2 Outbox + retry queue
- [ ] 9.3 Mirror log and undo via caffeine_tracker services
- [ ] 9.4 Verify against this repo's services.yaml and a real HA instance
