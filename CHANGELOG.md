# Changelog

Versions follow these rules:

- **major**: never;
- **minor**: a new language, or a big change to an existing one;
- **patch**: fixes and small additions.

## 1.0.11

- `notifications.scheduleChanged` (`{{group}}`): the message notification-service sends when a group's schedule changes.
- `bot.commands.notifications`: the command that turns those messages on or off (`triggers`, `description`,
  `currentOn`, `currentOff`, `choose`, `on`, `off`, `doneOn`, `doneOff`).

## 1.0.10

- `bot.commands.*.triggers`: the `/<name>` entries are gone (`/start`, `/ping`, `/status`, `/dateformat`, `/invite`,
  `/link`, `/setreferrer`, `/timeformat`); the bot answers `/<name>` of every command by itself. A trigger or
  `button` must not start with `/`.

## 1.0.9

- `bot.commands.export`: `text` now says the link will follow; new `ready` (`{{url}}`, `{{hours}}`) and `failed`,
  sent when the archive is built in the background.

## 1.0.8

- `bot.commands.export` for the personal data export: `button`, `description`, `text` (`{{url}}`, `{{hours}}`).

## 1.0.7

- `bot.commands.status` rewritten for the platform status from status-service: `service`, `states`, `noUptime`,
  `details`, `queues`, `queue`, `queuesEmpty`, `queuesUnavailable`, `outbox`, `outboxUnavailable`, `unavailable`.
  `ok` and `failed` are removed: the bot no longer probes services itself.

## 1.0.6

- `bot.wizard.<step>Empty` (`cityEmpty`, `schoolEmpty`, `facultyEmpty`, `groupEmpty`): the list of a setup step is
  empty and there is no earlier choice to go back to.

## 1.0.5

- `bot.errors.voiceTooLong` and `bot.errors.voiceUnavailable`: why a voice message has no transcript.

## 1.0.4

- `meta` section in every locale file: `name` (the language's own name) and `author`.

## 1.0.3

- Texts for the date format and time format settings: `common.dateTimeFormat` (date order and clock options),
  `bot.commands.dateFormat` and `bot.commands.timeFormat`.

## 1.0.2

- Texts for account linking (`bot.commands.link`) and the referral system (`bot.commands.invite`,
  `bot.commands.setReferrer`, `bot.joinReferrerGroup`), and `common.actions.yes`/`no`. Drafts

## 1.0.1

- Published only to Schedulty's private registry to keep all packages in one place; GitHub Packages publishing stopped. Outside users copy the files
  from `locales/`.

## 1.0.0

- Hello world!
