# account Specification

## Purpose

Defines the externally observable behavior of the Account plugin (`org.rdk.Account`), which records and returns the UTC time at which the hotel checkout state was last reset, persisting it across restarts.

## Overview

Scope: JSON-RPC API, persistence, lifecycle and configuration of the Account plugin.

## Description

The Account plugin is a Thunder plugin that facilitates managing hotel checkout operations. It exposes JSON-RPC methods to get and set the last checkout reset time (UTC epoch) and persists the value through the `org.rdk.PersistentStore` plugin so it survives restarts.

## Requirements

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

## Architecture / Design
- The plugin runs its implementation out of process; the plugin front-end registers the JSON-RPC methods and forwards calls to the implementation.
- The implementation depends on the `org.rdk.PersistentStore` plugin for storage (device scope, namespace `org.rdk.Account`, key `LastCheckoutResetTime`).
- Initialization waits up to 5000 ms for the implementation to be created.
- The front-end registers a remote-connection notification sink on initialization and unregisters it on deinitialization. The sink logs activation, and on deactivation of the implementation connection it asks the front-end to deactivate the plugin when the connection id matches.

```
  JSON-RPC client (port 9998)
          |
          v
  +-------------------------+    Root<IAccount>, out of process     +------------------------------+
  | Account (front-end)     | ------------------------------------> | AccountImplementation        |
  | IPlugin + JSONRPC       |    IConfiguration::Configure(shell)   | IAccount + IConfiguration    |
  | Notification sink       | <------------------------------------ |                              |
  +-------------------------+    connection Deactivated             +---------------+--------------+
                                                                                    |
                                                                                    | IStore2 (device scope)
                                                                                    v
                                                                    +------------------------------+
                                                                    | org.rdk.PersistentStore      |
                                                                    +------------------------------+
```

| Component | Responsibility | Code |
| :-- | :-- | :-- |
| Account (front-end) | Plugin lifecycle, JSON-RPC registration, information text, deactivation on implementation loss | `plugin/Account.h`, `plugin/Account.cpp` |
| Account::Notification | Remote-connection notification sink owned by the front-end | `plugin/Account.h` |
| AccountImplementation | `IAccount` get/set logic, store lookup via `Configure` | `plugin/AccountImplementation.h`, `plugin/AccountImplementation.cpp` |
| Module | Thunder module name and build reference declaration | `plugin/Module.h`, `plugin/Module.cpp` |
| Configuration | Callsign, autostart, precondition, root object locator | `plugin/Account.conf.in`, `plugin/CMakeLists.txt` |
| org.rdk.PersistentStore | External storage (not part of this repository) | n/a |

## External Interfaces
- JSON-RPC `org.rdk.Account.getLastCheckoutResetTime` (no params; result `resetTime`, uint64 UTC epoch, 0 if not available).
- JSON-RPC `org.rdk.Account.setLastCheckoutResetTime` (param `resetTime`, uint64 UTC epoch; null result on success).
- Consumed interface: `org.rdk.PersistentStore` (`IStore2`).
- No events or notifications are emitted.

| Result | Returned when |
| :-- | :-- |
| success (`ERROR_NONE`) | Value read, value written, or no value stored yet (get returns 0) |
| unavailable (`ERROR_UNAVAILABLE`) | The persistent store interface is not available |
| general error (`ERROR_GENERAL`) | Get: store error other than not-exist/unknown-key, or stored value is not an unsigned integer |
| store error (as returned) | Set: the persistent store rejects the write |

Example get request and response:
```json
{"jsonrpc": "2.0", "id": 0, "method": "org.rdk.Account.getLastCheckoutResetTime"}
{"jsonrpc": "2.0", "id": 0, "result": {"resetTime": 1719824400}}
```

Example set request and response:
```json
{"jsonrpc": "2.0", "id": 1, "method": "org.rdk.Account.setLastCheckoutResetTime", "params": {"resetTime": 1719824400}}
{"jsonrpc": "2.0", "id": 1, "result": null}
```

Curl usage examples are in `plugin/README.md`, which uses the versioned form `org.rdk.Account.1.<method>`.

## Performance
- No latency, throughput or resource targets are defined for this plugin; this section records the current timing-relevant behavior only.
- Each API call performs a single synchronous key read or write on `org.rdk.PersistentStore`; there is no polling, caching, background thread or event dispatch.
- Implementation start-up is bounded by a 5000 ms wait during initialization.
- The stored value is written with TTL 0 (no expiry).
- No performance tests exist and no results are tracked.

## Security

### Threat Model / Analysis
- Attack surface: the two JSON-RPC methods only; the plugin opens no sockets, files or other endpoints and emits no events.
- Caller authorization: the plugin performs no authentication or authorization itself; access control is left to the Thunder framework and its configuration.
- Untrusted input: `resetTime` is parsed by the JSON-RPC layer as an unsigned 64-bit integer; the store namespace and key are fixed and never derived from caller input.
- Untrusted stored data: the stored string is parsed as an unsigned integer; a parse failure is caught and reported as a general error.
- Data sensitivity: the value is a timestamp only; it is stored in device scope.

### Security Requirements (current behavior)
- The persisted value SHALL be written only under the fixed namespace `org.rdk.Account` and key `LastCheckoutResetTime`.
- Invalid stored data SHALL NOT crash the plugin; it SHALL be reported as a general error.
- An unavailable store SHALL be reported as an unavailable error rather than dereferenced.
- Missing or wrongly typed `resetTime` is treated as 0 (see Open Queries).

### Validation / Testing
- L1 tests: `SetLastCheckoutResetTime_InvalidPayloadMissingParam`, `SetLastCheckoutResetTime_InvalidPayloadWrongType`, `GetLastCheckoutResetTime_BoundaryMaxUint64`, `GetLastCheckoutResetTime_UnavailableResource`, `SetLastCheckoutResetTime_UnavailableResource`.
- No test covers a corrupt stored value, and no dedicated security or penetration tests exist.

## Versioning & Compatibility
- Plugin API version 1.0.0 (`IAccount`).
- Versioning scheme: major.minor.patch, declared as `API_VERSION_NUMBER_MAJOR`, `API_VERSION_NUMBER_MINOR` and `API_VERSION_NUMBER_PATCH` in `plugin/Account.cpp`; the implementation is registered as service version 1.0. Version changes are recorded in `plugin/CHANGELOG.md`.
- JSON-RPC methods may be called unversioned (`org.rdk.Account.<method>`) or with the major version (`org.rdk.Account.1.<method>`, as in `plugin/README.md`).
- Compatibility surface (current): method names `getLastCheckoutResetTime` and `setLastCheckoutResetTime`, the `resetTime` field name and uint64 type, and the persisted key (`org.rdk.Account` / `LastCheckoutResetTime`, device scope, decimal string). A device upgraded within version 1 keeps its stored value only while this persisted representation is unchanged.
- Migration / upgrade path: none exists or is required at version 1.0.0. Any change to the persisted representation requires an explicit migration of the stored value (see Open Queries).

## Conformance Testing & Validation
- Scenarios in the Requirements section are covered by L1 tests (`Tests/L1Tests/tests/test_Account.cpp`) and L2 tests (`Tests/L2Tests/tests/Account_L2Test.cpp`).
- L1 tests run the plugin against mocks (`Store2Mock`, `ServiceMock`, `COMLinkMock`); L2 tests activate `org.rdk.PersistentStore` and `org.rdk.Account` and use the real store.
- Running: L1 and L2 tests are executed by the CI workflows `.github/workflows/L1-tests.yml` and `.github/workflows/L2-tests.yml`, and locally with `act` as described in `Tests/README.md`. A passing run means every listed test passes; any failed test indicates a spec scenario is violated.
- Validation results are the CI run results of the above workflows; no results are stored in the repository.

| Requirement | Tests |
| :-- | :-- |
| Get last checkout reset time | L1 `GetLastCheckoutResetTime_Success`, `_DefaultValueWhenNotSet`, `_BoundaryZero`, `_BoundaryMaxUint64`; L2 `GetDefaultLastCheckoutResetTime_Success` |
| Get error handling | L1 `GetLastCheckoutResetTime_FailureFromStore`; no test for a corrupt stored value |
| Set last checkout reset time | L1 `SetLastCheckoutResetTime_Success`, `_BoundaryZero`, `_BoundaryMaxUint64`, `_InvalidPayloadMissingParam`, `_InvalidPayloadWrongType`, `_FailureFromStore`; L2 `SetAndGetLastCheckoutResetTime_Success`, `_ZeroBoundary`, `_MaxUint64Boundary`, `SetLastCheckoutResetTime_OverwriteValue` |
| Reset time persistence | L2 `SetAndGetLastCheckoutResetTime_Success` (round trip); no test checks the stored namespace, key and representation directly |
| Persistent store unavailable | L1 `SetLastCheckoutResetTime_UnavailableResource`, `GetLastCheckoutResetTime_UnavailableResource`; no test checks the initialization error message |
| Plugin lifecycle | Exercised by every test through fixture `Initialize`/`Deinitialize`; no dedicated test for creation failure, missing configuration interface or implementation process loss |
| Plugin configuration | No test for the information text or `Account.conf.in` values |

## Covered Code
- plugin/Account.h:
    - Account::Initialize
    - Account::Deinitialize
    - Account::Information
    - Account::Deactivated
    - Account::Notification::Notification
    - Account::Notification::~Notification
    - Account::Notification::Activated
    - Account::Notification::Deactivated
- plugin/Account.cpp:
    - Account::Account
    - Account::~Account
    - Account::Initialize
    - Account::Deinitialize
    - Account::Information
    - Account::Deactivated
- plugin/AccountImplementation.h:
    - AccountImplementation::Configure
    - AccountImplementation::GetLastCheckoutResetTime
    - AccountImplementation::SetLastCheckoutResetTime
- plugin/AccountImplementation.cpp:
    - AccountImplementation::AccountImplementation
    - AccountImplementation::~AccountImplementation
    - AccountImplementation::Configure
    - AccountImplementation::GetLastCheckoutResetTime
    - AccountImplementation::SetLastCheckoutResetTime
- plugin/Module.h
- plugin/Module.cpp
- plugin/Account.conf.in
- plugin/CMakeLists.txt
- Tests/L1Tests/tests/test_Account.cpp:
    - AccountTest
- Tests/L2Tests/tests/Account_L2Test.cpp:
    - Account_L2Test

---

## Open Queries
- Initialization failure behavior: if the persistent store is unavailable, `Initialize` returns an error message but the JSON-RPC methods are still registered. Is this intended?
- `Get` maps unexpected store errors to a general error, while `Set` returns the store error unchanged. Should error mapping be consistent?
- A missing or non-numeric `resetTime` in `setLastCheckoutResetTime` is treated as 0. Should this be rejected as invalid input?
- The `Platform` precondition is declared in `Account.conf.in` but not in the plugin metadata. Which is authoritative?
- No performance or security requirements are specified. Are any required?
- Should access to `setLastCheckoutResetTime` be restricted beyond the Thunder framework's own access control?
- What latency or start-up targets, if any, should apply to the API and to implementation start-up (currently a 5000 ms wait)?
- Which compatibility guarantees should be promised for the persisted value and API names, and who owns migration if the persisted format changes?
- Lifecycle failure paths (implementation creation failure, missing configuration interface, implementation process loss), corrupt stored value, unknown-key handling, stored representation and information text have no dedicated tests.

## References
- https://github.com/rdkcentral/entservices-apis/tree/main/apis/Account/IAccount.h
- /home/user/Desktop/OPENSPEC/ACCOUNT/Account.md
- plugin/README.md
- plugin/CHANGELOG.md
- Tests/README.md

## Change History
- [2026-12-24] - openspec-templater - Restructured to match spec template.
- [2026-12-24] - openspec-coverage follow-up - Added architecture diagram and component map, interface errors and examples, security analysis, versioning scheme, performance notes, test traceability; listed `Account::Notification` methods and module files in Covered Code.
