# Spec Delta

## Purpose
Make Apple Health the single record of caffeine, and keep it in step with logged caffeine so Health is the long-term record.

## ADDED Requirements

### Requirement: Write on log
The system SHALL write a dietary caffeine sample to Apple Health for every log when authorized.

#### Scenario: Logged drink
- **WHEN** a 63 mg log is saved
- **THEN** a 63 mg dietaryCaffeine sample with the log timestamp exists in Health

### Requirement: Delete on undo
The system SHALL delete the Health sample when its log is deleted.

#### Scenario: Undo
- **WHEN** the user deletes a log
- **THEN** its Health sample is removed

### Requirement: Health is required
The system SHALL require Apple Health write access to log drinks, and SHALL explain why during onboarding.

#### Scenario: First launch
- **WHEN** the user finishes onboarding
- **THEN** the Health permission sheet is shown before the board is usable

#### Scenario: Access denied or revoked
- **WHEN** Health write access is denied or later revoked
- **THEN** logging is paused and a clear prompt links to Settings to re-enable it
