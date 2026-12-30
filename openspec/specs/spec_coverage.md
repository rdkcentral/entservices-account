# Openspec Coverage Report

Generated: 2026-12-24 (re-run after improvements; previous score 60.8)
Scope: `plugin/` production code vs `openspec/specs/`
Specs scanned: `openspec/specs/account/spec.md` (this report is excluded)

## Total Score: 85.5 / 100

| Category | Weight | Previous | Score |
| :-- | :-- | :-- | :-- |
| Code to Spec Coverage | 40 | 33.3 | 40.0 |
| Architecture HLA Specification | 10 | 5.0 | 10.0 |
| External Interface Specification | 10 | 9.0 | 10.0 |
| Security Specification | 10 | 1.0 | 7.0 |
| Versioning & Compatibility Specification | 10 | 4.0 | 8.0 |
| Conformance Testing Automation and Validation | 10 | 7.5 | 8.0 |
| Performance Specification | 10 | 1.0 | 2.5 |
| **Total** | **100** | **60.8** | **85.5** |

## Code to Spec Coverage (40.0 / 40)

Method inventory (production code in `plugin/`, 15 methods; `Module.cpp`/`Module.h` contain only macros and are listed as files):

| File | Methods | Covered |
| :-- | :-- | :-- |
| plugin/Account.cpp | `Account::Account`, `~Account`, `Initialize`, `Deinitialize`, `Information`, `Deactivated` | 6 / 6 |
| plugin/AccountImplementation.cpp | `AccountImplementation::AccountImplementation`, `~AccountImplementation`, `Configure`, `GetLastCheckoutResetTime`, `SetLastCheckoutResetTime` | 5 / 5 |
| plugin/Account.h (inline) | `Account::Notification::Notification`, `~Notification`, `Activated`, `Deactivated` | 4 / 4 |

| Sub-criterion | Weight | Result | Score |
| :-- | :-- | :-- | :-- |
| Reference Coverage | 20 | 15 / 15 methods = 100% (no `// Spec:` comments found) | 20.0 |
| Spec Existence | 10 | 1 / 1 referenced spec exists (`account`) = 100% | 10.0 |
| Spec Completeness | 5 | 1 / 1 spec has Overview, Description, Requirements = 100% | 5.0 |
| No Orphaned Code | 5 | 15 / 15 methods covered = 100% | 5.0 |
| **Subtotal** | **40** | | **40.0** |

## Architecture HLA Specification (10.0 / 10)

| Sub-criterion | Weight | Score | Notes |
| :-- | :-- | :-- | :-- |
| Presence of HLA spec | 3 | 3.0 | `Architecture / Design` section |
| Clarity of diagrams | 3 | 3.0 | ASCII component diagram showing front-end, implementation, PersistentStore and the calls between them |
| Component/module mapping | 2 | 2.0 | Component table covers front-end, notification sink, implementation, module, configuration, external store |
| Traceability to code | 2 | 2.0 | Each component row names its source files |

## External Interface Specification (10.0 / 10)

| Sub-criterion | Weight | Score | Notes |
| :-- | :-- | :-- | :-- |
| Presence of interface spec | 3 | 3.0 | `External Interfaces` section plus API requirements |
| Defined inputs/outputs | 3 | 3.0 | Params, results, types, result-code table |
| Documentation completeness | 2 | 2.0 | Result codes, example JSON requests/responses, no-events statement |
| Validation/examples | 2 | 2.0 | JSON examples, `plugin/README.md` curl usage, L1/L2 tests |

## Security Specification (7.0 / 10)

| Sub-criterion | Weight | Score | Notes |
| :-- | :-- | :-- | :-- |
| Presence of security spec | 3 | 3.0 | Dedicated section with three subsections |
| Threat model/analysis | 3 | 2.0 | Attack surface, authorization, untrusted input and data sensitivity analysed from code; no formal threat model |
| Security requirements | 2 | 1.5 | Current-behavior requirements; no authorization requirement defined (open query) |
| Validation/testing | 2 | 0.5 | Robustness tests (malformed payload, boundary value, unavailable store); no test for corrupt stored value and no dedicated security tests |

## Versioning & Compatibility Specification (8.0 / 10)

| Sub-criterion | Weight | Score | Notes |
| :-- | :-- | :-- | :-- |
| Presence of versioning spec | 3 | 3.0 | Section present with content |
| Versioning scheme defined | 3 | 3.0 | major.minor.patch, source constants, versioned callsign, CHANGELOG |
| Backward/forward compatibility | 2 | 1.0 | Compatibility surface documented; guarantees not confirmed (open query) |
| Migration/upgrade path | 2 | 1.0 | States none required at 1.0.0 and that format changes need migration; no migration procedure |

## Conformance Testing Automation and Validation (8.0 / 10)

| Sub-criterion | Weight | Score | Notes |
| :-- | :-- | :-- | :-- |
| Presence of conformance tests | 3 | 3.0 | L1 (13 tests), L2 (5 tests), CI workflows |
| Test coverage | 3 | 2.0 | Requirement-to-test table added; corrupt stored value, stored representation, initialization error message, lifecycle failure paths, deactivation and `Account.conf.in` values untested |
| Test documentation | 2 | 2.0 | How to run and interpret documented in spec and `Tests/README.md` |
| Validation results | 2 | 1.0 | Results exist only in CI runs; not tracked in repo |

## Performance Specification (2.5 / 10)

| Sub-criterion | Weight | Score | Notes |
| :-- | :-- | :-- | :-- |
| Presence of performance spec | 3 | 2.0 | Section records current timing-relevant behavior (single synchronous store call, 5000 ms start-up wait, TTL 0) |
| Defined metrics | 3 | 0.5 | Only the existing 5000 ms start-up bound; no latency or throughput targets |
| Test coverage for performance | 2 | 0.0 | None |
| Results & validation | 2 | 0.0 | None |

## Gaps

### Missing or mismatched specs
- None.

### Orphaned code
- None. All 15 production methods are listed in `Covered Code`.

## Remaining Suggestions
1. Performance (largest remaining gap): decide latency and start-up targets, add a timing test, and record results. This needs product input, so it is left as an open query rather than invented.
2. Security: decide whether `setLastCheckoutResetTime` needs extra access control; add a requirement and tests.
3. Conformance: add L1 tests for corrupt stored value, stored representation, initialization error message, implementation creation failure, missing configuration interface and implementation connection loss (not done: source code must stay unchanged).
4. Versioning: confirm compatibility guarantees and a migration procedure for the persisted value.
5. Validation results: publish CI test results (for example as a badge or report) so they are tracked.
6. No source or test code was changed; only files under `openspec/` were modified.
