# Spec Delta

## Purpose
Log drinks from outside the app: widgets, Lock Screen, Siri and Shortcuts.

## ADDED Requirements

### Requirement: Interactive widget
The system SHALL provide a Home Screen widget showing the current level and buttons for up to three favourite drinks.

#### Scenario: Tap in widget
- **WHEN** the user taps a favourite in the widget
- **THEN** the drink is logged without opening the app and the level updates

### Requirement: Lock Screen widget
The system SHALL provide a Lock Screen widget showing level and the sleep-cutoff time.

#### Scenario: Glance
- **WHEN** the user views the Lock Screen
- **THEN** the current mg and "under 50 by HH:MM" are visible

### Requirement: Siri and Shortcuts
The system SHALL expose a LogDrink intent accepting a drink and a count.

#### Scenario: Voice command
- **WHEN** the user says "Log two flat whites"
- **THEN** two Flat White logs are saved and Siri confirms the new level
