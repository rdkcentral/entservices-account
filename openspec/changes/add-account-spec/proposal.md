# Proposal

## Why

The Account Thunder plugin (`org.rdk.Account`) has no OpenSpec specification, so its externally observable behavior (JSON-RPC API, persistence, lifecycle, configuration) is only defined by code and tests. A baseline spec is needed to guide future changes.

## What Changes

- Add a single baseline spec, `account`, documenting the plugin's current behavior as-is.
- Cover the `IAccount` JSON-RPC methods `getLastCheckoutResetTime` and `setLastCheckoutResetTime`.
- Cover persistence through `org.rdk.PersistentStore` (`IStore2`).
- Cover plugin lifecycle (out-of-process implementation, configure, deactivation) and plugin configuration.
- No code changes; no behavior changes.

## Capabilities

### New Capabilities
- `account`: Hotel checkout reset-time tracking exposed by the Account plugin, including API, persistence, lifecycle and configuration.

### Modified Capabilities

## Impact

- New spec only: `openspec/specs/account/spec.md` (after sync).
- Source of truth reviewed: `plugin/Account.cpp`, `plugin/Account.h`, `plugin/AccountImplementation.cpp`, `plugin/AccountImplementation.h`, `plugin/Account.conf.in`, `plugin/CMakeLists.txt`, L1/L2 tests.
