# Spec Delta

## Purpose

Defines what the server guarantees to an extension: how a developer adds one, how an operator enables it, and what an enabled extension receives and may do.

## ADDED Requirements

### Requirement: Added as a self-contained unit

A developer SHALL be able to add an extension to the server as one self-contained unit that carries a unique name, without changing the server core or any other extension.

Invariant: adding an extension changes only the files of that extension and the list of extensions the server knows.

#### Scenario: Extension added

- **WHEN** a developer adds an extension and puts its name in the list of extensions the server knows
- **THEN** the server knows the extension by its name, and the server core and the other extensions are unchanged

#### Scenario: Name given twice

- **WHEN** two extensions carry the same name
- **THEN** the server refuses to start and names the duplicated name

### Requirement: Enabled by the operator

The server SHALL start an extension only when the operator enables it by name.

Invariant: an extension is started and receives updates exactly when its name is among the enabled extensions of the settings.

#### Scenario: Enabled extension runs

- **WHEN** the operator enables an extension that the server knows
- **THEN** the server starts the extension and it receives every update

#### Scenario: Extension not enabled

- **WHEN** the server knows an extension and the operator does not enable it
- **THEN** the server does not start it and it receives no update

#### Scenario: Enabled extension unknown

- **WHEN** the operator enables an extension that the server does not know
- **THEN** the server refuses to start and names the unknown extension

### Requirement: Receives every update

The server SHALL pass every update it receives from Telegram to every enabled extension as Telegram sent it, in the order the updates arrive.

Invariant: for every update `u` the server receives and every enabled extension `e`, `e` receives `u`; for updates `u1` received before `u2`, `e` receives `u1` before `u2`.

#### Scenario: Update delivered to every enabled extension

- **WHEN** the server receives an update and two extensions are enabled
- **THEN** both extensions receive that update as Telegram sent it

#### Scenario: Order kept

- **WHEN** the server receives two updates one after the other
- **THEN** each enabled extension receives the two updates in that order

### Requirement: Calls the Bot API as the bot

An enabled extension SHALL be able to call any Bot API method as the bot through the server, including methods that the server itself never calls. The server SHALL NOT hand the bot token to an extension.

Invariant: nothing the server hands to an extension contains the token.

#### Scenario: Method the server does not use

- **WHEN** an enabled extension calls a Bot API method that the server itself never calls
- **THEN** the call reaches Telegram as the bot and the extension receives Telegram's answer

#### Scenario: Telegram answers with an error

- **WHEN** Telegram answers the call of an extension with an error
- **THEN** the extension receives the error with the description of Telegram

#### Scenario: Token not handed over

- **WHEN** an extension is started and receives updates
- **THEN** nothing the server hands to it contains the token

### Requirement: Told when it starts and when the server stops

The server SHALL tell every enabled extension when it starts and when the server stops.

Invariant: an enabled extension is told to start before it receives any update; once started, it is told to stop before the server exits and receives no update after that.

#### Scenario: Told to start before the first update

- **WHEN** the server starts
- **THEN** every enabled extension is told to start before the first update is delivered to it

#### Scenario: Told to stop before exit

- **WHEN** the server stops, by the operator or through a failure that ends the server
- **THEN** every started extension is told to stop before the server exits, and no update is delivered afterwards

### Requirement: Fails at start

When an enabled extension fails when it is told to start, the server SHALL report the failure naming the extension and SHALL exit with a failure status.

#### Scenario: Extension fails to start

- **WHEN** an enabled extension fails when it is told to start
- **THEN** the server reports the failure naming the extension and exits with a failure status

### Requirement: Isolated while running

A failure of one extension while the server runs SHALL NOT stop the server or any other extension.

Invariant: when an enabled extension fails while handling an update, the server still delivers that update to every other enabled extension and keeps receiving updates.

#### Scenario: Extension fails on an update

- **WHEN** an enabled extension fails while handling an update
- **THEN** the server reports the failure naming the extension, delivers the update to the other enabled extensions, and keeps receiving updates

#### Scenario: Extension fails when told to stop

- **WHEN** an enabled extension fails when it is told to stop
- **THEN** the server reports the failure naming the extension and still stops

### Requirement: Offers services to other extensions

An enabled extension SHALL be able to offer services to the other enabled extensions under a name, and to use the services they offer under a name.

Invariant: the services an extension can use are exactly those offered by the enabled extensions, and they are available before it is told to start.

#### Scenario: Service offered and used

- **WHEN** an enabled extension offers a service under a name and another enabled extension asks for the services offered under that name
- **THEN** the asking extension receives every service offered under that name

#### Scenario: Service of an extension that is not enabled

- **WHEN** an extension is not enabled
- **THEN** no service of that extension is available to any extension

#### Scenario: Services available at start

- **WHEN** an enabled extension is told to start
- **THEN** the services of the other enabled extensions are available to it at that moment
