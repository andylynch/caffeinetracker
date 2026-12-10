# Spec Delta

## Purpose
Let Nerd Mode users mirror their logs to their own Home Assistant instance running the caffeine_tracker integration.

## ADDED Requirements

### Requirement: Opt-in, Nerd Mode only
The system SHALL offer the Home Assistant bridge only when Nerd Mode is enabled, and SHALL make no connection to Home Assistant until the user configures it.

#### Scenario: Default
- **WHEN** Nerd Mode is off or the bridge is not configured
- **THEN** the app makes no network calls

### Requirement: Bring your own URL and token
The system SHALL ship with no default or hardcoded Home Assistant endpoint or credentials. The user supplies both their instance URL and their long-lived access token, and the token is stored in the Keychain and sent only to that URL.

#### Scenario: Fresh install
- **WHEN** Nerd Mode is enabled for the first time
- **THEN** the URL and token fields are empty and no connection is attempted

### Requirement: HTTPS only
The system SHALL accept only `https://` URLs, SHALL reject `http://` URLs with an explanation, and SHALL NOT disable certificate validation.

#### Scenario: Plain HTTP entered
- **WHEN** the user enters an `http://` URL
- **THEN** the app refuses it and explains that HTTPS is required

#### Scenario: Self-signed certificate
- **WHEN** the instance uses a certificate the device does not trust
- **THEN** the connection fails with a clear message, and the user can install their CA on the device

#### Scenario: Remove
- **WHEN** the user clears the bridge settings
- **THEN** the URL, token and any queued calls are deleted

#### Scenario: Connect
- **WHEN** the user enters their HA URL and token and taps Test
- **THEN** the app confirms the connection and shows the available caffeine_tracker devices to pick from

### Requirement: Mirror logs
The system SHALL call `caffeine_tracker.log_consumption` with the log's `mg`, `label` (drink name) and `timestamp`, targeting the chosen device.

#### Scenario: Log a flat white
- **WHEN** the user logs a 130 mg Flat White with the bridge on
- **THEN** HA receives a log of 130 mg labelled "Flat White" with the same timestamp

### Requirement: Mirror undo
The system SHALL call `caffeine_tracker.remove_last_consumption` (or `remove_consumption` by event ID where known) when a mirrored log is deleted.

#### Scenario: Undo
- **WHEN** the user undoes a mirrored log
- **THEN** the matching event is removed in HA

### Requirement: Queue when offline
The system SHALL queue mirror calls while HA is unreachable and retry them in order, without delaying or blocking local logging.

#### Scenario: Away from home network
- **WHEN** HA cannot be reached
- **THEN** logging works as normal and queued calls are sent when it is reachable

### Requirement: Health stays the record
The system SHALL treat the app and Apple Health as the source of truth; the bridge is one-way, app to HA.

#### Scenario: Conflict
- **WHEN** an event is changed in HA
- **THEN** the app's data is not modified
