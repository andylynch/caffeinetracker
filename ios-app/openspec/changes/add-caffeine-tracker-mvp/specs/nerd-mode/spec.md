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

### Requirement: Assistant for questions
The system SHALL let Nerd Mode users ask questions about their data and the model (e.g. "Why is my cutoff 11pm?").

#### Scenario: Explain a number
- **WHEN** the user asks why the cutoff is 11pm
- **THEN** the assistant explains using their logs, half-life and threshold

#### Scenario: Privacy
- **WHEN** the assistant needs a hosted model
- **THEN** it asks for explicit consent and sends only the figures it needs
