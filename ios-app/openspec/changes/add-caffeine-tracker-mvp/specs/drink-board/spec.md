# Spec Delta

## Purpose
The home screen: a visual board of the user's own drinks that can be logged with one tap.

## ADDED Requirements

### Requirement: Visual drink board
The system SHALL show the user's drinks as a masonry grid of cards, each with name, caffeine mg and an icon.

#### Scenario: First launch
- **WHEN** the app opens for the first time
- **THEN** the board shows the preset drinks

### Requirement: One-tap logging
The system SHALL log one serving of a drink when its card is tapped.

#### Scenario: Tap a card
- **WHEN** the user taps the "Espresso" card
- **THEN** a log of the drink's mg at the current time is saved
- **AND** the card's tally badge increases by 1

### Requirement: Daily tally badges
The system SHALL show on each card how many times it was logged today.

#### Scenario: Thirteen espressos, two flat whites
- **WHEN** Espresso has 13 logs and Flat White has 2 today
- **THEN** the badges read 13 and 2

### Requirement: Undo
The system SHALL let the user remove the most recent log of a drink by long-pressing its badge.

#### Scenario: Mistaken tap
- **WHEN** the user undoes the latest Flat White log
- **THEN** the log is deleted and the badge decreases by 1

### Requirement: Custom drinks
The system SHALL let users create, edit, favourite and reorder drinks.

#### Scenario: Add a drink
- **WHEN** the user adds "Dad's moka" at 90 mg
- **THEN** it appears on the board and can be logged

### Requirement: Icons by default, photos optional
The system SHALL give every drink a built-in icon and SHALL let the user optionally replace it with their own photo.

#### Scenario: Add a photo
- **WHEN** the user picks a photo for "Dad's moka"
- **THEN** the card shows the photo cropped to the card style
- **AND** removing the photo restores the icon
