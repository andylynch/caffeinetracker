# Spec Delta

## Purpose
Estimate how much caffeine is currently in the user's system and when it will be low enough to sleep.

## ADDED Requirements

### Requirement: Live level
The system SHALL compute current caffeine as the sum of each log's mg decayed by a configurable half-life (default 5 hours).

#### Scenario: Single drink
- **WHEN** one 100 mg drink was logged 5 hours ago with the default half-life
- **THEN** the level is 50 mg

### Requirement: Sleep cutoff
The system SHALL show the time at which the level falls below a threshold (default 50 mg).

#### Scenario: Evening coffee
- **WHEN** the level is 180 mg now
- **THEN** the app shows the future time the level drops below 50 mg

### Requirement: Daily limit
The system SHALL show daily total against a configurable limit (default 400 mg).

#### Scenario: Over the limit
- **WHEN** today's total exceeds the limit
- **THEN** the total is highlighted, without blocking logging
