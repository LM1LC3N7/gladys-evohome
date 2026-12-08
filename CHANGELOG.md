# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Evohome, Resideo and Honeywell Home completed (README, docs); no logo, the Resideo terms grant no licence on its logo and marks

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-24

### Added

- **Allow the commands** option, off by default: until it is on, a zone
  setpoint, a system mode, the hot water on or Boost and "back to the
  schedule" are refused from the dashboard and the scenes, with a message.
  The system mode **Heating off**, a zone **off** and the hot water **off**
  always work. Turn it on to drive the heating from Gladys.

### Changed

- **Driving the heating from Gladys now needs the option above** (it worked
  without it in 0.1.1): tick "Allow the commands" in the configuration if a
  dashboard or a scene sets setpoints, modes or the hot water. A setpoint at
  the zone minimum (the frost floor, 5 °C) counts as a stop and never needs it.
- Integration SDK 0.16.1; the devices say `should_poll: false` (Gladys 5.3
  never polls them, the integration reads the cloud itself); the test runner
  stops a hanging test after 60 s.

## [0.1.1] - 2026-10-16

### Added

- Total Connect Comfort account (the e-mail and password of the Evohome app,
  international portal): the session is kept in `/data` and renewed with its
  refresh token, so a restart does not sign in again; a refused password is
  reported and never retried on its own (Honeywell blocks accounts that
  insist).
- Choice of the location when the account has several (its name or number);
  "Test the connection" lists them.
- One device for the Evohome system: its mode (Auto, Economy, Away, Day off,
  Custom, Heating off, Auto with every zone reset, as the controller allows),
  the end of a temporary mode, the active faults.
- One device per heating zone: temperature, setpoint, heating on/off, setpoint
  mode (follow schedule, permanent or temporary override) and the end of the
  override, low battery, faults.
- One device for the hot water: tank temperature, on/off, mode (schedule, on,
  boost, off) and the end of the override, low battery, faults.
- Setpoints from Gladys held for a configurable time (60 minutes by default,
  then the schedule resumes) or until changed again; heating off holds a zone
  at its minimum; back to the schedule from the setpoint mode.
- Scene actions: set the system mode (permanently, for hours or for days),
  set a zone setpoint (for minutes or permanently), put a zone back on its
  schedule, set the hot water (on, off, schedule, for minutes or permanently).
- Scene triggers: system mode changed outside Gladys, fault detected, fault
  cleared.
- One status read every 5 minutes by default (1 minute minimum), only the
  values that changed sent to Gladys, pauses after errors and as long as
  Honeywell asks after a 429, cloud badges marked unreachable when the
  gateway loses its connection.
- Feature and mode names in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-evohome/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-evohome/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-evohome/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-evohome/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-evohome/releases/tag/v0.1.1
