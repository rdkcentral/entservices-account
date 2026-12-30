# Spec Delta

## Purpose

Defines the externally observable behavior of the Account plugin (`org.rdk.Account`), which records and returns the UTC time at which the hotel checkout state was last reset, persisting it across restarts.

## ADDED Requirements

### Requirement: Get last checkout reset time
The plugin SHALL expose the JSON-RPC method `org.rdk.Account.getLastCheckoutResetTime`, which takes no parameters and returns an object with an unsigned 64-bit integer `resetTime` (UTC epoch).

#### Scenario: Value previously stored
- **WHEN** a reset time has been stored and `getLastCheckoutResetTime` is called
- **THEN** the response contains `resetTime` equal to the stored value

#### Scenario: Value never set
- **WHEN** no reset time has been stored and `getLastCheckoutResetTime` is called
- **THEN** the call succeeds and `resetTime` is 0

#### Scenario: Boundary values
- **WHEN** the stored value is 0 or 18446744073709551615
- **THEN** `resetTime` is returned unchanged

### Requirement: Get error handling
The `getLastCheckoutResetTime` method SHALL return a general error when the persistent store fails for any reason other than the value not existing, or when the stored value is not a valid unsigned integer.

#### Scenario: Store read failure
- **WHEN** the persistent store returns an error other than not-exist or unknown-key
- **THEN** the call fails with a general error

#### Scenario: Corrupt stored value
- **WHEN** the stored value cannot be converted to an unsigned 64-bit integer
- **THEN** the call fails with a general error

### Requirement: Set last checkout reset time
The plugin SHALL expose the JSON-RPC method `org.rdk.Account.setLastCheckoutResetTime`, taking an unsigned 64-bit integer `resetTime` (UTC epoch), and SHALL return a null result on success.

#### Scenario: Successful set and read back
- **WHEN** `setLastCheckoutResetTime` is called with `resetTime` 1719824400 and the store accepts it
- **THEN** the call succeeds with a null result and a later `getLastCheckoutResetTime` returns 1719824400

#### Scenario: Overwrite
- **WHEN** `setLastCheckoutResetTime` is called twice with different values
- **THEN** `getLastCheckoutResetTime` returns the most recently set value

#### Scenario: Boundary values
- **WHEN** `resetTime` is 0 or 18446744073709551615
- **THEN** the value is accepted and returned unchanged by a later get

#### Scenario: Missing or wrongly typed parameter
- **WHEN** `resetTime` is absent or not a number
- **THEN** the value is treated as 0 and the call succeeds

#### Scenario: Store write failure
- **WHEN** the persistent store rejects the write
- **THEN** the call fails with the error returned by the store

### Requirement: Reset time persistence
The plugin SHALL persist the reset time through the `org.rdk.PersistentStore` plugin in device scope, under namespace `org.rdk.Account` and key `LastCheckoutResetTime`, as a decimal string with no expiry.

#### Scenario: Stored representation
- **WHEN** `setLastCheckoutResetTime` is called with 1719824400
- **THEN** the store receives device-scope namespace `org.rdk.Account`, key `LastCheckoutResetTime`, value "1719824400" and TTL 0

#### Scenario: Survives plugin restart
- **WHEN** a reset time is set, the plugin is deactivated and reactivated
- **THEN** `getLastCheckoutResetTime` returns the previously set value

### Requirement: Persistent store unavailable
When the `org.rdk.PersistentStore` interface cannot be obtained, the plugin SHALL report the failure at initialization and SHALL return an unavailable error for both API methods.

#### Scenario: Store missing at initialization
- **WHEN** the plugin is initialized and `org.rdk.PersistentStore` is not available
- **THEN** initialization returns the error message "Account could not be configured"

#### Scenario: API call without store
- **WHEN** either API method is called and the store interface is unavailable
- **THEN** the call fails with an unavailable error

### Requirement: Plugin lifecycle
The plugin SHALL run its implementation out of process, SHALL fail initialization with an error message if the implementation cannot be created or does not provide configuration support, and SHALL release all resources on deinitialization.

#### Scenario: Successful initialization
- **WHEN** the plugin is activated and the implementation is created within 5000 ms and configured
- **THEN** initialization returns an empty message and the Account JSON-RPC methods are registered

#### Scenario: Implementation creation failure
- **WHEN** the implementation cannot be instantiated
- **THEN** initialization returns "Account plugin could not be initialised"

#### Scenario: Implementation lacks configuration interface
- **WHEN** the implementation does not provide a configuration interface
- **THEN** initialization returns "Account implementation did not provide a configuration interface"

#### Scenario: Deinitialization
- **WHEN** the plugin is deactivated
- **THEN** the JSON-RPC methods are unregistered, the implementation and its remote connection are released and terminated

#### Scenario: Implementation process dies
- **WHEN** the out-of-process implementation connection is lost
- **THEN** the plugin is deactivated with a failure reason

### Requirement: Plugin configuration
The plugin SHALL be registered with callsign `org.rdk.Account`, with API version 1.0.0, SHALL NOT start automatically by default, and SHALL declare the `Platform` precondition in its configuration.

#### Scenario: Default configuration
- **WHEN** the plugin configuration is generated with defaults
- **THEN** callsign is `org.rdk.Account`, autostart is false, precondition is `Platform`, and the implementation library is loaded as the root object

#### Scenario: Plugin information
- **WHEN** plugin information is requested
- **THEN** it states that the plugin facilitates managing hotel checkout operations
