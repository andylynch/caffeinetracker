# Spec Delta

## Purpose
Show a few playful, low-pressure facts about the user's caffeine habits.

## ADDED Requirements

### Requirement: Insight cards
The system SHALL show one insight card at a time, swipeable, from: espresso equivalents today, peak hour, longest streak under the limit, and a weekly personality label.

#### Scenario: Espresso equivalents
- **WHEN** today's total is 265 mg
- **THEN** the card shows about 4.2 espressos

### Requirement: Insufficient data
The system SHALL hide cards that need more history than exists.

#### Scenario: New user
- **WHEN** fewer than 3 days of logs exist
- **THEN** streak and weekly-label cards are not shown
