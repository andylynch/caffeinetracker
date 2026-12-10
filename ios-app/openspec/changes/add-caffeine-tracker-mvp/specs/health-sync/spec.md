# Spec Delta

## Purpose
Keep Apple Health in step with logged caffeine so Health is the long-term record.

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

### Requirement: Works without permission
The system SHALL keep working locally if Health access is denied.

#### Scenario: Denied
- **WHEN** the user denies Health access
- **THEN** logging still works and a dismissible banner offers to enable it
