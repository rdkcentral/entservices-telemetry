# Openspec Coverage Report

Date: 2026-12-23
Specs scanned: `openspec/specs/telemetry/spec.md`
Code scanned: `plugin/*.cpp`, `plugin/*.h`

## Total Score: 88 / 100 (previous run: 70.1)

| Category | Weight | Previous | Score |
| :-- | :-: | :-: | :-: |
| Code to Spec Coverage | 40 | 36.1 | 40 |
| Architecture HLA Specification | 10 | 9 | 10 |
| External Interface Specification | 10 | 9 | 10 |
| Security Specification | 10 | 5 | 8 |
| Versioning & Compatibility Specification | 10 | 5 | 8 |
| Conformance Testing Automation and Validation | 10 | 6 | 8 |
| Performance Specification | 10 | 0 | 4 |
| **Total** | **100** | **70.1** | **88** |

## Code to Spec Coverage (40 / 40)

Method inventory: 45 functions defined in production code (`Telemetry.cpp` 6, `Telemetry.h` inline 5, `TelemetryImplementation.cpp` 23, `TelemetryImplementation.h` inline 11). `Module.cpp` and `Module.h` define no functions. `## Covered Code` now names every one of them explicitly, so the result no longer depends on counting class entries as covering their members.

| Sub-criterion | Weight | Result | Score |
| :-- | :-: | :-- | :-: |
| Reference Coverage | 20 | 45 / 45 methods = 100% (no `// Spec:` comments; spec mapping is the only signal) | 20 |
| Spec Existence | 10 | 1 / 1 referenced spec exists in `openspec/specs/` | 10 |
| Spec Completeness | 5 | 1 / 1 spec has Overview, Description and Requirements | 5 |
| No Orphaned Code | 5 | 0 orphaned methods | 5 |

### Previously orphaned methods, now covered

| File | Methods |
| :-- | :-- |
| plugin/TelemetryImplementation.cpp | `t2EventHandler`, `t2OnAbortEventHandler` |
| plugin/TelemetryImplementation.h | `PowerManagerNotification::PowerManagerNotification`, `~PowerManagerNotification`, `baseInterface` |
| plugin/TelemetryImplementation.h | `UserSettingsNotification::UserSettingsNotification`, `~UserSettingsNotification` |

Also made explicit (were covered only through class entries): the `Telemetry` and `TelemetryImplementation` constructors and destructors, `Telemetry::Notification` members, and the four `Job` members.

## Architecture HLA Specification (10 / 10)

| Sub-criterion | Score | Evidence |
| :-- | :-: | :-- |
| Presence of HLA spec (3) | 3 | `## Architecture / Design` |
| Clarity of diagrams (3) | 3 | ASCII diagram of plugin, implementation and external dependencies |
| Component/module mapping (2) | 2 | Component table covering front end, implementation, async dispatch, rbus callbacks, PowerManager, UserSettings, profile seeding, opt-out store, build and config |
| Traceability to code (2) | 2 | Each component row names the files and symbols that implement it |

## External Interface Specification (10 / 10)

| Sub-criterion | Score | Evidence |
| :-- | :-: | :-- |
| Presence (3) | 3 | `## External Interfaces` with method, event and dependency tables |
| Inputs/outputs defined (3) | 3 | Parameters and results for all 6 methods and the event, plus the error code list |
| Documentation completeness (2) | 2 | Follows the code; mismatches against `Telemetry.md` are recorded in Open Queries |
| Validation/examples (2) | 2 | JSON-RPC request and response examples, and test traceability in the Conformance section |

## Security Specification (8 / 10)

| Sub-criterion | Score | Evidence |
| :-- | :-: | :-- |
| Presence (3) | 3 | `## Security` |
| Threat model/analysis (3) | 2 | Threat table with asset, mitigation and residual gap; not a formal model |
| Security requirements (2) | 2 | Four SHALL statements for validation, escaping, locking and logging |
| Validation/testing (2) | 1 | Negative-path L1 and L2 tests exist; no dedicated security or fuzz tests |

## Versioning & Compatibility Specification (8 / 10)

| Sub-criterion | Score | Evidence |
| :-- | :-: | :-- |
| Presence (3) | 3 | `## Versioning & Compatibility` |
| Scheme defined (3) | 2 | `MAJOR.MINOR.PATCH` with all four version identifiers listed; they still disagree (Open Queries) |
| Backward/forward compatibility (2) | 2 | Client contract, optional config keys with defaults, persisted flag format, `HAS_RBUS` behavior |
| Migration/upgrade path (2) | 1 | No data migration needed and client action stated; no formal upgrade procedure |

## Conformance Testing Automation and Validation (8 / 10)

| Sub-criterion | Score | Evidence |
| :-- | :-: | :-- |
| Presence (3) | 3 | L1 (12 tests) and L2 (20 tests), run by `tests-trigger.yml` on pull requests |
| Test coverage (3) | 2 | Requirement-to-test table covers all requirements; gaps are listed (missing opt-out file, duplicate `Register`, `Deactivated`, timing) |
| Test documentation (2) | 2 | Spec references `Tests/README.md` and the L1 and L2 workflows |
| Validation results (2) | 1 | CI uploads an lcov coverage artifact; no results are recorded in the repository |

## Performance Specification (4 / 10)

| Sub-criterion | Score | Evidence |
| :-- | :-: | :-- |
| Presence (3) | 3 | `## Performance` |
| Defined metrics (3) | 1 | Timeouts, retry budget and non-blocking behavior are listed; no throughput or latency targets exist in the source |
| Test coverage for performance (2) | 0 | No test measures them |
| Results & validation (2) | 0 | None |

## Remaining Suggestions

1. Reconcile the four version identifiers (1.2.2, 1.0, 1.1.6, 1.0.0).
2. Add tests for `isOptOutTelemetry` with a missing flag file, duplicate `Register`, and `Deactivated` handling.
3. Add a timing test for the PowerManager retry budget and the standby-entry upload trigger, or define real latency targets.
4. Add negative tests for oversized `logApplicationEvent` input and malformed default profile content.
5. Record L1 and L2 results (for example a link to the CI run) in the spec.
