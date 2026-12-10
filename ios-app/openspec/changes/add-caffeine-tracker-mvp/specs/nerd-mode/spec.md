# Spec Delta

## Purpose
An optional advanced layer for users who want to see and tune how the caffeine model works.

## ADDED Requirements

### Requirement: Nerd Mode is optional
The system SHALL hide all Nerd Mode features until the user enables it in Settings.

#### Scenario: Default
- **WHEN** the app is first installed
- **THEN** only the simple board and level are visible

### Requirement: Tunable model
The system SHALL let Nerd Mode users edit half-life, absorption time, sleep threshold and daily limit, and view the decay curve.

#### Scenario: Change half-life
- **WHEN** the user sets half-life to 6 hours
- **THEN** the level, cutoff time and widgets recompute with 6 hours

### Requirement: Personal half-life with a prior
The system SHALL estimate a personal half-life by combining a prior (default 5 hours) with the user's feedback, and SHALL show the estimate and its uncertainty.

#### Scenario: Not enough data
- **WHEN** the user has given little feedback
- **THEN** the estimate stays close to the prior and is labelled low confidence

### Requirement: Explain this number
The system SHALL let Nerd Mode users tap the level, cutoff time or daily total to see how it was calculated, using their own logs and settings, with no network access.

#### Scenario: Why is my cutoff 11pm?
- **WHEN** the user taps the cutoff time
- **THEN** a panel lists the contributing logs, the half-life and threshold, and the working
