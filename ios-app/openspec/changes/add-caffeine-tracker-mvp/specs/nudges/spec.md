# Spec Delta

## Purpose
Optional, friendly reminders that help the user protect their sleep without nagging.

## ADDED Requirements

### Requirement: Opt-in nudges
The system SHALL send no nudges unless the user turns them on.

#### Scenario: Default state
- **WHEN** the app is first installed
- **THEN** nudges are off and the user is offered them once, in a friendly way

### Requirement: Sleep-cutoff nudge
The system SHALL, when enabled, notify the user shortly before their last-coffee time with a light-hearted message.

#### Scenario: Last coffee
- **WHEN** it is 30 minutes before the last-coffee time
- **THEN** a notification such as "Last call for coffee - sweet dreams later" is shown

### Requirement: Quiet hours and tone
The system SHALL respect quiet hours and at most one nudge per day.

#### Scenario: Already nudged
- **WHEN** a nudge was already sent today
- **THEN** no further nudge is sent
