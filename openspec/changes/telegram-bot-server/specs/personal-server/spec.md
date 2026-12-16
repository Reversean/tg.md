# Spec Delta

## Purpose

Lets an operator run a personal copy of Telegram Rich MD as their own bot: provide the settings, start it, keep it running, see what it does, stop it, and change and share it.

## ADDED Requirements

### Requirement: Runs as the operator's bot

The server SHALL run as the bot that belongs to the token the operator provides. At start, the server SHALL ask Telegram whether the token is valid before it receives any update and runs any extension.

Invariant: no update is received and no extension is run before Telegram has confirmed the token.

#### Scenario: Token confirmed

- **WHEN** the operator starts the server with a token that Telegram confirms
- **THEN** the server reports the bot's username in its output and receives the updates of that bot

#### Scenario: Bot without a username

- **WHEN** Telegram confirms the token and holds no username for the bot
- **THEN** the server reports the bot's name and that it has no username, and receives the updates of that bot

#### Scenario: Token rejected at start

- **WHEN** the operator starts the server with a token that Telegram rejects
- **THEN** the server reports the rejection, does not report a bot, and exits with a failure status

### Requirement: Takes the settings from the operator

The server SHALL take the bot token and the enabled extensions from settings that the operator provides at start, separately from the program files. The delivered program files SHALL contain no token. The server SHALL refuse to start when a required setting is missing or a setting is invalid, and SHALL name the setting in its output.

#### Scenario: Settings complete

- **WHEN** the operator provides a token and enabled extensions, each naming an extension that the server knows
- **THEN** the server starts with these settings

#### Scenario: Required setting missing

- **WHEN** the operator starts the server without a token
- **THEN** the server names the missing setting and exits with a failure status without contacting Telegram

#### Scenario: Setting invalid

- **WHEN** a setting has a value of the wrong form, such as enabled extensions that are not a list of names
- **THEN** the server names the setting and the fault, and exits with a failure status without contacting Telegram

#### Scenario: No extension enabled

- **WHEN** the operator provides a token and enables no extension
- **THEN** the server starts and runs with no extension

### Requirement: Keeps the token out of its output

The server SHALL never write the bot token to its output.

Invariant: for every line the server writes, the line does not contain the token.

#### Scenario: Output written

- **WHEN** the server writes its start report, an update report or a failure
- **THEN** the written text does not contain the token

#### Scenario: Token inside a failure text

- **WHEN** a failed request to Telegram names its request address and the address contains the token
- **THEN** the server writes the failure with a placeholder in place of the token

### Requirement: Reports what it does

The server SHALL write to its output: at start, the bot and the enabled extensions, or that none is enabled; for every update it receives, the kind of the update; for every failure, its cause; and that it stopped.

#### Scenario: Start report

- **WHEN** the server has started
- **THEN** its output names the bot and the enabled extensions, or that none is enabled

#### Scenario: Update received

- **WHEN** the server receives an update from Telegram
- **THEN** its output names the kind of the update

#### Scenario: Stopped

- **WHEN** the server stops
- **THEN** its output states that the server stopped

### Requirement: Keeps running until stopped

The server SHALL keep running until the operator stops it. A failure that can resolve by itself SHALL be reported and retried; a failure that cannot SHALL be reported and SHALL end the server with a failure status.

Retried: Telegram cannot be reached or answers that it is unavailable. Ending: Telegram rejects the token, or reports that another program receives the updates of the same bot.

#### Scenario: Telegram unreachable at start

- **WHEN** the operator starts the server and Telegram cannot be reached
- **THEN** the server reports it and keeps trying until Telegram confirms the token, then runs

#### Scenario: Telegram unreachable while running

- **WHEN** Telegram cannot be reached while the server runs
- **THEN** the server reports it, keeps running, and receives updates again once Telegram is reachable

#### Scenario: Token rejected while running

- **WHEN** Telegram rejects the token while the server runs
- **THEN** the server reports it and exits with a failure status

#### Scenario: Another program receives the updates of the bot

- **WHEN** Telegram reports that another program receives the updates of the same bot
- **THEN** the server reports it and exits with a failure status

#### Scenario: Operator stops the server

- **WHEN** the operator stops the server
- **THEN** the server stops receiving updates and exits with a success status

### Requirement: Comes with run instructions

The server SHALL come with instructions that take an operator from a fresh copy to a running personal copy and back to a stopped one: what the machine needs, how to obtain a bot token from BotFather, how to provide the settings, how to start and how to stop.

#### Scenario: Instructions followed to a running copy

- **WHEN** a person follows the instructions on a machine that has what the server needs
- **THEN** every documented command runs as written and the server starts as their bot and reports its username

#### Scenario: Instructions followed to a stopped copy

- **WHEN** a person follows the instructions to stop the server
- **THEN** the server exits with a success status

### Requirement: May be changed and shared

The server SHALL be distributed with a license that allows anyone to run it, to change it and to share it, including changed versions.

#### Scenario: License received with the server

- **WHEN** anyone obtains the server
- **THEN** they receive the license text with it, and the license permits use, modification and redistribution
