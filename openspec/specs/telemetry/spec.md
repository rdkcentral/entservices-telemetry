# Telemetry Plugin Specification

## Purpose
Define the behavior of the `org.rdk.Telemetry` Thunder plugin: application event logging, on-demand report upload and abort, report-profile status, opt-out management, and power-mode and privacy-mode integration.

## Overview
The `Telemetry` Thunder plugin (callsign `org.rdk.Telemetry`) exposes `Exchange::ITelemetry` over JSON-RPC and COM-RPC. It lets clients log application events, trigger or abort on-demand telemetry (T2) report uploads, set the report-profile status, and manage the telemetry opt-out flag. It also reacts to power-mode changes and forwards the user privacy mode to the T2 service.

## Description
The plugin is split into two libraries:

- `Telemetry` (`libWPEFrameworkTelemetry.so`) is the in-process JSON-RPC front end. It spawns the implementation as a Thunder root object, registers the JSON-RPC methods, and relays `OnReportUpload` notifications.
- `TelemetryImplementation` (`libWPEFrameworkTelemetryImplementation.so`) implements `ITelemetry` and `IConfiguration`. It talks to rbus (T2), the RFC API, the filesystem, `org.rdk.PowerManager` and, when rbus is available, `org.rdk.UserSettings`.

Behavior in this specification follows the source code. Where the example values in the generated `Telemetry.md` differ from the code (for example the `setReportProfileStatus` status values), the code is authoritative.

## Requirements

### Requirement: Plugin Registration and Configuration
The plugin SHALL register as `org.rdk.Telemetry` and be configurable through the generated plugin configuration.

#### Scenario: Default configuration
- **WHEN** the plugin configuration is generated with defaults
- **THEN** `callsign` is `org.rdk.Telemetry`, `autostart` is `false`, and the precondition is `Platform`
- **AND** `startuporder` is set only when `PLUGIN_TELEMETRY_STARTUPORDER` is non-empty
- **AND** `root.locator` is `libWPEFrameworkTelemetryImplementation.so` and `root.mode` is `PLUGIN_TELEMETRY_MODE`

#### Scenario: Profile path configuration
- **WHEN** `t2PersistentFolder` or `defaultProfilesFile` is set in the plugin configuration
- **THEN** the values are used in place of the defaults `/opt/.t2reportprofiles/` and `/etc/t2profiles/default.json`

### Requirement: Plugin Lifecycle
The plugin SHALL create the implementation as an out-of-process root object, configure it, and expose its API on activation. It SHALL release all resources on deactivation.

#### Scenario: Successful initialization
- **WHEN** `Initialize` is called and `TelemetryImplementation` is created within 5000 ms
- **THEN** `IConfiguration::Configure` is invoked with the plugin shell
- **AND** the plugin registers its `ITelemetry::INotification` and the JSON-RPC methods and returns an empty message

#### Scenario: Implementation creation fails
- **WHEN** the root object cannot be created
- **THEN** `Initialize` returns `Telemetry plugin could not be initialised`

#### Scenario: Missing configuration interface
- **WHEN** the implementation does not provide `IConfiguration`
- **THEN** `Initialize` returns `Telemetry implementation did not provide a configuration interface`

#### Scenario: Configure fails
- **WHEN** `IConfiguration::Configure` returns a non-zero code
- **THEN** `Initialize` returns `Telemetry could not be configured`

#### Scenario: Deinitialization
- **WHEN** `Deinitialize` is called
- **THEN** the plugin unregisters its notification and the JSON-RPC methods, releases the `IConfiguration` and `ITelemetry` interfaces, and terminates the remote connection if one exists

#### Scenario: Remote process crash
- **WHEN** the remote connection with the plugin's connection ID is deactivated
- **THEN** the plugin submits a `DEACTIVATED` job with reason `FAILURE` for itself

### Requirement: Configure Behavior
On `Configure`, the implementation SHALL keep a reference to the shell, connect to `org.rdk.PowerManager`, retrieve the privacy mode when rbus is supported, and seed the default report profile.

#### Scenario: PowerManager connection
- **WHEN** `Configure` runs
- **THEN** the implementation connects to `org.rdk.PowerManager` (retry interval 200 ms, up to 25 retries) and registers for power mode changes once

#### Scenario: Privacy mode on startup (rbus build)
- **WHEN** `Configure` runs and `HAS_RBUS` is defined
- **THEN** the implementation obtains `org.rdk.UserSettings`, registers for its notifications, and forwards the current privacy mode (see Privacy Mode Forwarding)

### Requirement: Default Report Profile Seeding
The implementation SHALL seed the T2 report profiles from the default profiles file when the persistent folder holds no profile.

#### Scenario: Persistent folder empty or missing
- **WHEN** `Configure` runs and the persistent folder is missing or contains no entries other than `.` and `..`
- **AND** the default profiles file is readable and non-empty
- **THEN** its content, with double quotes escaped, is written to the RFC parameter `Device.X_RDKCENTRAL-COM_T2.ReportProfiles` using caller ID `Telemetry`

#### Scenario: Persistent folder already populated
- **WHEN** the persistent folder contains at least one entry
- **THEN** no RFC parameter is written

#### Scenario: Default profile unusable
- **WHEN** the default profiles file cannot be opened, has size 0, or cannot be fully read
- **THEN** an error is logged and no RFC parameter is written
- **AND** `Configure` still returns `ERROR_NONE`

#### Scenario: RFC write fails
- **WHEN** writing `ReportProfiles` returns a non-success status
- **THEN** an error is logged and `Configure` still returns `ERROR_NONE`

### Requirement: setReportProfileStatus
The `setReportProfileStatus` method SHALL accept the `status` strings `STARTED` and `COMPLETE` and update the RFC parameter `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.Telemetry.FTUEReport.Enable`.

#### Scenario: COMPLETE status
- **WHEN** `status` is `COMPLETE`
- **THEN** the RFC parameter is set to the boolean `true` and the call returns `ERROR_NONE` with a null result

#### Scenario: STARTED status
- **WHEN** `status` is `STARTED`
- **THEN** the RFC parameter is set to the boolean `false` and the call returns `ERROR_NONE` with a null result

#### Scenario: Invalid or empty status
- **WHEN** `status` is empty or any other value
- **THEN** the call returns `ERROR_GENERAL` and no RFC parameter is written

#### Scenario: RFC write fails
- **WHEN** the RFC write returns a non-success status
- **THEN** the call returns `ERROR_GENERAL`

### Requirement: logApplicationEvent
The `logApplicationEvent` method SHALL forward an application event name and value to the telemetry (T2) message interface.

#### Scenario: Valid event
- **WHEN** `eventName` and `eventValue` are both non-empty
- **THEN** the event is sent through `Utils::Telemetry::sendMessage` and the call returns `ERROR_NONE` with a null result

#### Scenario: Missing parameter
- **WHEN** `eventName` or `eventValue` is empty
- **THEN** the call returns `ERROR_GENERAL` and nothing is sent

### Requirement: uploadReport
The `uploadReport` method SHALL trigger an asynchronous on-demand report upload by invoking the rbus method `Device.X_RDKCENTRAL-COM_T2.UploadDCMReport`.

#### Scenario: Upload triggered
- **WHEN** rbus is available and the asynchronous invocation succeeds
- **THEN** the call returns `ERROR_NONE` with a null result
- **AND** the rbus callback later emits an `onReportUpload` notification

#### Scenario: rbus open failure
- **WHEN** the rbus connection (component `TelemetryThunderPlugin`) cannot be opened
- **THEN** the call returns `ERROR_OPENING_FAILED`

#### Scenario: rbus invoke failure
- **WHEN** `rbusMethod_InvokeAsync` returns an error
- **THEN** the call returns `ERROR_RPC_CALL_FAILED`

#### Scenario: No rbus support
- **WHEN** the plugin is built without `HAS_RBUS`
- **THEN** the call returns `ERROR_NOT_EXIST`

### Requirement: abortReport
The `abortReport` method SHALL request cancellation of an in-progress report upload by invoking the rbus method `Device.X_RDKCENTRAL-COM_T2.AbortDCMReport`.

#### Scenario: Abort triggered
- **WHEN** rbus is available and the asynchronous invocation succeeds
- **THEN** the call returns `ERROR_NONE` with a null result

#### Scenario: rbus open failure
- **WHEN** the rbus connection cannot be opened
- **THEN** the call returns `ERROR_OPENING_FAILED`

#### Scenario: rbus invoke failure
- **WHEN** `rbusMethod_InvokeAsync` returns an error
- **THEN** the call returns `ERROR_RPC_CALL_FAILED`

#### Scenario: No rbus support
- **WHEN** the plugin is built without `HAS_RBUS`
- **THEN** the call returns `ERROR_NOT_EXIST`

### Requirement: onReportUpload Notification
The plugin SHALL emit the `onReportUpload` JSON-RPC event to registered observers when the T2 upload callback fires.

#### Scenario: Upload succeeded
- **WHEN** the rbus callback reports no error and `UPLOAD_STATUS` equals `SUCCESS`
- **THEN** `onReportUpload` is emitted with `telemetryUploadStatus` carrying `UPLOAD_SUCCESS`

#### Scenario: Upload failed or status missing
- **WHEN** `UPLOAD_STATUS` is any value other than `SUCCESS`, is absent, or the rbus callback reports an error
- **THEN** `onReportUpload` is emitted with `telemetryUploadStatus` carrying `UPLOAD_FAILURE`

#### Scenario: Observer registration
- **WHEN** the same notification is registered twice
- **THEN** it is stored once, and `Unregister` of an unknown notification returns `ERROR_GENERAL`

### Requirement: setOptOutTelemetry
The `setOptOutTelemetry` method SHALL persist the opt-out flag to `/opt/tmtryoptout` as the text `true` or `false`.

#### Scenario: Flag written
- **WHEN** the file can be opened for writing
- **THEN** it is overwritten with `true` or `false` matching `Opt-Out`
- **AND** the call returns `ERROR_NONE` with `success` set to `true`

#### Scenario: Write failure
- **WHEN** the file cannot be opened for writing
- **THEN** the call returns `ERROR_GENERAL` with `success` set to `false`

### Requirement: isOptOutTelemetry
The `isOptOutTelemetry` method SHALL report the opt-out flag stored in `/opt/tmtryoptout`.

#### Scenario: Flag present
- **WHEN** the file exists and is non-empty
- **THEN** `Opt-Out` is `true` if the content contains `true`, otherwise `false`
- **AND** `success` is `true` and the call returns `ERROR_NONE`

#### Scenario: Flag absent
- **WHEN** the file is missing or empty
- **THEN** `Opt-Out` SHALL be `false`, `success` is `true`, and the call returns `ERROR_NONE`
- **NOTE** The current implementation leaves the `optOut` output unassigned in this case (see Open Queries)

### Requirement: Power-Mode-Driven Reporting
The implementation SHALL trigger or abort T2 reports in response to `org.rdk.PowerManager` mode changes.

#### Scenario: Entering standby from ON
- **WHEN** the power state changes from `ON` to `STANDBY` or `STANDBY_LIGHT_SLEEP`
- **THEN** an `uploadReport` job is submitted to the worker pool

#### Scenario: Entering deep sleep
- **WHEN** the new power state is `STANDBY_DEEP_SLEEP` (from any state)
- **THEN** an `abortReport` job is submitted to the worker pool

#### Scenario: Other transitions
- **WHEN** the transition matches neither case above
- **THEN** no report action is taken

### Requirement: Privacy Mode Forwarding
When built with `HAS_RBUS`, the implementation SHALL forward the user privacy mode to T2 by setting the rbus property `Device.X_RDKCENTRAL-COM_Privacy.PrivacyMode`.

#### Scenario: Privacy mode known at startup or changed
- **WHEN** `org.rdk.UserSettings` returns the privacy mode during `Configure`, or emits `OnPrivacyModeChanged`
- **THEN** the mode string is set on the rbus property (opening the rbus handle if necessary)

#### Scenario: Forwarding failure
- **WHEN** `GetPrivacyMode`, `rbus_open` or `rbus_set` fails
- **THEN** an error is logged and no exception propagates

#### Scenario: UserSettings unavailable
- **WHEN** `org.rdk.UserSettings` cannot be obtained
- **THEN** an error is logged and `Configure` continues

## Architecture / Design

```
+--------------------+  COM-RPC   +-------------------------+
| Telemetry          |----------->| TelemetryImplementation |
| (JSON-RPC, events) | IConfig    | (out-of-process root)   |
+--------------------+            +------------+------------+
                                               |
   +----------------+--------------+-----------+--------------+
   v                v              v                          v
 PowerManager   rbus -> T2       RFC API                UserSettings
 (mode change)  (Upload/Abort    (ReportProfiles,       (privacy mode,
                 DCMReport)       FTUEReport.Enable)     HAS_RBUS only)
                                 /opt/tmtryoptout (file)
```

- Notifications and report jobs are dispatched through `Core::IWorkerPool` using a `Job` object; access to the observer list is guarded by `_adminLock`.
- `TelemetryImplementation::_instance` is a process-wide singleton used by the static rbus callbacks.

Component to code mapping:

| Component | Responsibility | Code |
| :-- | :-- | :-- |
| Plugin front end | Lifecycle, JSON-RPC registration, event relay, remote crash handling | `plugin/Telemetry.h`, `plugin/Telemetry.cpp` (`Telemetry`, `Telemetry::Notification`) |
| Implementation | `ITelemetry` and `IConfiguration` implementation, observer list, rbus, RFC and opt-out file access | `plugin/TelemetryImplementation.h`, `plugin/TelemetryImplementation.cpp` |
| Async dispatch | Worker-pool jobs for upload, abort and `onReportUpload` | `TelemetryImplementation::Job`, `dispatchEvent`, `Dispatch` |
| rbus callbacks | Convert T2 upload results into `onReportUpload` events | `t2EventHandler`, `t2OnAbortEventHandler`, `onReportUploadStatus` |
| PowerManager integration | Standby and deep-sleep triggered report actions | `PowerManagerNotification`, `InitializePowerManager`, `registerEventHandlers`, `onPowerModeChanged` |
| UserSettings integration | Privacy mode propagation to T2 (`HAS_RBUS`) | `UserSettingsNotification`, `getPrivacyMode`, `notifyT2PrivacyMode` |
| Profile seeding | Default T2 report profile installation | `setRFCReportProfiles` |
| Opt-out store | `/opt/tmtryoptout` persistence | `SetOptOutTelemetry`, `IsOptOutTelemetry`, `getFileContent` |
| Build and configuration | Library targets, config keys, rbus detection | `plugin/CMakeLists.txt`, `plugin/Telemetry.config`, `plugin/Telemetry.conf.in` |

## External Interfaces

JSON-RPC under callsign `org.rdk.Telemetry` (interface `Exchange::ITelemetry`, see `Telemetry.md`):

| Method / Event | Parameters | Result |
| :-- | :-- | :-- |
| `setReportProfileStatus` | `status`: `STARTED` or `COMPLETE` | null |
| `logApplicationEvent` | `eventName`, `eventValue` (non-empty strings) | null |
| `uploadReport` | none | null |
| `abortReport` | none | null |
| `setOptOutTelemetry` | `Opt-Out`: bool | `{ success: bool }` |
| `isOptOutTelemetry` | none | `{ Opt-Out: bool, success: bool }` |
| `onReportUpload` (event) | `telemetryUploadStatus`: string | n/a |

External dependencies:

| Dependency | Use |
| :-- | :-- |
| rbus `Device.X_RDKCENTRAL-COM_T2.UploadDCMReport` / `AbortDCMReport` | Report upload and abort |
| rbus `Device.X_RDKCENTRAL-COM_Privacy.PrivacyMode` | Privacy mode propagation |
| RFC `Device.X_RDKCENTRAL-COM_T2.ReportProfiles`, `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.Telemetry.FTUEReport.Enable` | Profile seeding and status |
| `org.rdk.PowerManager`, `org.rdk.UserSettings` | Power mode and privacy mode notifications |
| `/opt/tmtryoptout` | Opt-out persistence |

Usage examples (JSON-RPC over `http://127.0.0.1:9998/jsonrpc`; values follow the code):

```jsonc
// logApplicationEvent
{"jsonrpc": "2.0", "id": 2, "method": "org.rdk.Telemetry.logApplicationEvent", "params": {"eventName": "UserLogin", "eventValue": "Success"}}
{"jsonrpc": "2.0", "id": 2, "result": null}

// setReportProfileStatus
{"jsonrpc": "2.0", "id": 4, "method": "org.rdk.Telemetry.setReportProfileStatus", "params": {"status": "COMPLETE"}}
{"jsonrpc": "2.0", "id": 4, "result": null}

// uploadReport (abortReport is identical apart from the method name)
{"jsonrpc": "2.0", "id": 5, "method": "org.rdk.Telemetry.uploadReport"}
{"jsonrpc": "2.0", "id": 5, "result": null}

// setOptOutTelemetry
{"jsonrpc": "2.0", "id": 3, "method": "org.rdk.Telemetry.setOptOutTelemetry", "params": {"Opt-Out": true}}
{"jsonrpc": "2.0", "id": 3, "result": {"success": true}}

// isOptOutTelemetry
{"jsonrpc": "2.0", "id": 1, "method": "org.rdk.Telemetry.isOptOutTelemetry"}
{"jsonrpc": "2.0", "id": 1, "result": {"Opt-Out": true, "success": true}}

// invalid status
{"jsonrpc": "2.0", "id": 4, "method": "org.rdk.Telemetry.setReportProfileStatus", "params": {"status": "enabled"}}
// fails with ERROR_GENERAL
```

Error codes returned by the implementation: `ERROR_GENERAL` (invalid or empty input, file or RFC failure), `ERROR_OPENING_FAILED` (rbus open), `ERROR_RPC_CALL_FAILED` (rbus invoke), `ERROR_NOT_EXIST` (no rbus support).

## Performance
The source defines no throughput or latency benchmarks; the following timing and blocking constraints are fixed in code:

| Constraint | Value | Code |
| :-- | :-- | :-- |
| Implementation root object creation timeout | 5000 ms | `Telemetry::Initialize` |
| PowerManager connection retry | every 200 ms, up to 25 retries (about 5 s) | `InitializePowerManager` |
| `uploadReport` and `abortReport` | non-blocking; result is delivered later through the rbus callback | `UploadReport`, `AbortReport` |
| Power-mode reaction | upload and abort are submitted to the worker pool and never run on the PowerManager notification thread | `onPowerModeChanged` |
| `onReportUpload` delivery | dispatched through the worker pool | `dispatchEvent`, `Dispatch` |

No automated test measures these values (see Open Queries).

## Security
Threat analysis of the current behavior:

| Threat | Asset | Current mitigation | Residual gap |
| :-- | :-- | :-- | :-- |
| Unauthorized caller disables or triggers telemetry (`setOptOutTelemetry`, `uploadReport`, `abortReport`) | Telemetry behavior and privacy preference | Access control by the Thunder security agent; the plugin performs no caller check | Plugin relies entirely on the framework |
| Tampering with `/opt/tmtryoptout` | Opt-out flag | Flag is read back as `true` only when the content contains `true` | Plain-text file; the plugin sets no file permissions |
| Malformed or oversized default profile file | RFC `ReportProfiles` value | File must open, be non-empty and be read in full; double quotes are escaped before the RFC call | Content is not otherwise validated as JSON |
| Abusive or malformed application events | T2 message channel | Both `eventName` and `eventValue` must be non-empty | No length or character limits |
| Invalid report-profile status | FTUE report RFC flag | Only `STARTED` and `COMPLETE` are accepted | None |
| Privacy mode not propagated | User privacy preference | Failures to read or set the mode are logged and do not crash the plugin | No retry; T2 can hold a stale mode |
| Duplicate or stale observers | Observer list | Duplicate registration is ignored and the list is guarded by `_adminLock` | None |

Security requirements:
- The plugin SHALL reject empty or unsupported `setReportProfileStatus` values and empty `logApplicationEvent` parameters with `ERROR_GENERAL`.
- The plugin SHALL escape double quotes in the default profile before passing it to the RFC API.
- The plugin SHALL protect the observer list with `_adminLock`.
- The plugin SHALL log, not propagate, failures to read or forward the privacy mode.

Security-relevant validation: the negative-path tests `InitializeZeroSizeDefaultProfile`, `InitializeDefaultProfileRFCFailure`, `LogApplicationEventFailureUsingComrpc` and `TelemetrylogApplicationFailureEventUsingJsonrpc`, and the invalid-status checks in `TelemetryTest.Plugin`. There are no dedicated security or fuzz tests.

## Versioning & Compatibility
Versioning scheme: `MAJOR.MINOR.PATCH`. Three version identifiers exist:

| Identifier | Value | Location |
| :-- | :-- | :-- |
| Plugin metadata and `SERVICE_REGISTRATION(Telemetry)` | 1.2.2 (`API_VERSION_NUMBER_*`) | `plugin/Telemetry.cpp` |
| `SERVICE_REGISTRATION(TelemetryImplementation)` | 1.0 | `plugin/TelemetryImplementation.cpp` |
| Repository release tag | 1.1.6 | `CHANGELOG.md` (generated by `auto-changelog`) |
| `Exchange::ITelemetry` documented version | 1.0.0 | `Telemetry.md`, `entservices-apis` |

Compatibility:
- JSON-RPC method names, parameter names (including `Opt-Out`) and the callsign `org.rdk.Telemetry` form the client-facing contract; changing them requires a MAJOR bump.
- Configuration keys `t2PersistentFolder` and `defaultProfilesFile` are optional; when absent the code falls back to `/opt/.t2reportprofiles/` and `/etc/t2profiles/default.json`, so older configuration files keep working.
- The opt-out flag file format (`true` or `false` text in `/opt/tmtryoptout`) is persisted across upgrades and must stay readable.
- Without `HAS_RBUS`, `uploadReport` and `abortReport` return `ERROR_NOT_EXIST` and privacy mode forwarding is unavailable.

Migration and upgrade:
- No data migration is required; existing opt-out and profile files are read as-is.
- Builds gain or lose rbus features at build time through `HAS_RBUS` detection in `plugin/CMakeLists.txt`; deployments must match the platform's rbus availability.
- Clients that used example status values such as `enabled` must switch to `STARTED` or `COMPLETE`.

## Conformance Testing & Validation
Test strategy: L1 unit tests with mocks and L2 tests over COM-RPC and JSON-RPC, built from `entservices-testframework` and run by `.github/workflows/tests-trigger.yml` (`L1-tests.yml`, `L2-tests.yml`) on pull requests. The gcc `with-coverage` job generates an lcov report and uploads it as a CI artifact. Instructions for running the tests locally are in `Tests/README.md`.

Requirement to test traceability:

| Requirement | Tests |
| :-- | :-- |
| Plugin Registration and Lifecycle | L1 `RegisteredMethods`, `Plugin` |
| Default Report Profile Seeding | L1 `InitializeDefaultProfile`, `InitializeDefaultProfileRFCFailure`, `InitializeZeroSizeDefaultProfile`, `InitializePersistentFolder`; L2 `ValidateDefaultProfilesFileUsingComrpc` |
| setReportProfileStatus | L1 `Plugin`; L2 `TelemetrysetReportProfileStatusUsingJsonrpc`, `SetReportProfileStatusUsingComrpc` |
| logApplicationEvent | L2 `LogApplicationEventUsingComrpc`, `LogApplicationEventFailureUsingComrpc`, `TelemetrylogApplicationEventUsingJsonrpc`, `TelemetrylogApplicationFailureEventUsingJsonrpc` |
| uploadReport | L1 `uploadLogs*`; L2 `UploadReportUsingComrpc`, `UploadReportFailureCaseUsingComrpc` |
| abortReport | L2 `AbortReportUsingComrpc`, `AbortReportFailurecaseUsingComrpc`, `TelemetryAbortReportUsingJsonrpc`, `TelemetryAbortReportFailureCaseUsingJsonrpc` |
| onReportUpload Notification | L1 `uploadLogsCallbackFailed`, `uploadLogsGetValueFailure`, `uploadLogsFailure`, `uploadLogs`; L2 `TelemetryReportUploadErrorCheckUsingJsonrpc`, `OnReportUploadStatusWithNoUploadStatusUsingComrpc` |
| setOptOutTelemetry and isOptOutTelemetry | L2 `SetOptOutTelemetry_COMRPC`, `SetOptOutTelemetry_JsonRPC` |
| Power-Mode-Driven Reporting | L2 `TriggerOnPowerModeChangeEvent_LIGHTSLEEP`, `TriggerOnPowerModeChangeEvent_DEEPSLEEP` |
| Privacy Mode Forwarding | L2 `TriggerOnPrivacyModeChangedNotification_COMRPC` |

Known test gaps: `isOptOutTelemetry` with a missing or empty flag file, duplicate `Register` and unknown `Unregister`, `Deactivated` crash handling, and timing constraints in Performance.

## Covered Code
- plugin/Telemetry.h:
    - Telemetry
    - Telemetry::Notification
    - Telemetry::Notification::Notification
    - Telemetry::Notification::~Notification
    - Telemetry::Notification::Activated
    - Telemetry::Notification::Deactivated
    - Telemetry::Notification::OnReportUpload
- plugin/Telemetry.cpp:
    - Telemetry::Telemetry
    - Telemetry::~Telemetry
    - Telemetry::Initialize
    - Telemetry::Deinitialize
    - Telemetry::Information
    - Telemetry::Deactivated
- plugin/TelemetryImplementation.h:
    - TelemetryImplementation
    - TelemetryImplementation::PowerManagerNotification
    - TelemetryImplementation::PowerManagerNotification::PowerManagerNotification
    - TelemetryImplementation::PowerManagerNotification::~PowerManagerNotification
    - TelemetryImplementation::PowerManagerNotification::OnPowerModeChanged
    - TelemetryImplementation::PowerManagerNotification::baseInterface
    - TelemetryImplementation::UserSettingsNotification
    - TelemetryImplementation::UserSettingsNotification::UserSettingsNotification
    - TelemetryImplementation::UserSettingsNotification::~UserSettingsNotification
    - TelemetryImplementation::UserSettingsNotification::OnPrivacyModeChanged
    - TelemetryImplementation::Job
    - TelemetryImplementation::Job::Job
    - TelemetryImplementation::Job::~Job
    - TelemetryImplementation::Job::Create
    - TelemetryImplementation::Job::Dispatch
- plugin/TelemetryImplementation.cpp:
    - TelemetryImplementation::TelemetryImplementation
    - TelemetryImplementation::~TelemetryImplementation
    - t2EventHandler
    - t2OnAbortEventHandler
    - TelemetryImplementation::Register
    - TelemetryImplementation::Unregister
    - TelemetryImplementation::Configure
    - TelemetryImplementation::InitializePowerManager
    - TelemetryImplementation::registerEventHandlers
    - TelemetryImplementation::onPowerModeChanged
    - TelemetryImplementation::dispatchEvent
    - TelemetryImplementation::Dispatch
    - TelemetryImplementation::setRFCReportProfiles
    - TelemetryImplementation::SetReportProfileStatus
    - TelemetryImplementation::LogApplicationEvent
    - TelemetryImplementation::UploadReport
    - TelemetryImplementation::AbortReport
    - TelemetryImplementation::SetOptOutTelemetry
    - TelemetryImplementation::IsOptOutTelemetry
    - TelemetryImplementation::getFileContent
    - TelemetryImplementation::getPrivacyMode
    - TelemetryImplementation::notifyT2PrivacyMode
    - TelemetryImplementation::onReportUploadStatus
- plugin/Telemetry.config:
    - callsign, autostart, preconditions, root (mode, locator, t2PersistentFolder, defaultProfilesFile)
- plugin/Telemetry.conf.in:
    - callsign, autostart, precondition, root (mode, locator), t2PersistentFolder, defaultProfilesFile
- plugin/CMakeLists.txt:
    - PLUGIN_TELEMETRY_STARTUPORDER, PLUGIN_T2_PERSISTENT_FOLDER, PLUGIN_DEFAULT_PROFILES_FILE, HAS_RBUS detection
- Tests/L1Tests/tests/test_Telemetry.cpp:
    - TelemetryTest (RegisteredMethods, InitializeDefaultProfile, InitializePersistentFolder, Plugin, uploadLogs*)
- Tests/L2Tests/tests/Telemetry_L2Test.cpp:
    - Telemetry_L2test (LogApplicationEvent*, UploadReport*, AbortReport*, SetReportProfileStatus*, SetOptOutTelemetry*, TriggerOnPowerModeChangeEvent*, TriggerOnPrivacyModeChangedNotification_COMRPC)

---

## Open Queries
- `isOptOutTelemetry` leaves `optOut` unassigned when `/opt/tmtryoptout` is missing or empty. The spec requires `false`; the code should initialize it.
- `Dispatch` passes `params.String()` of a `JsonObject` to `OnReportUpload`, so `telemetryUploadStatus` may contain serialized JSON (`{"telemetryUploadStatus":"UPLOAD_SUCCESS"}`) rather than the bare status. L1 tests expect the serialized form. Confirm the intended wire format.
- `Telemetry.md` examples (`"enabled"`, `"success"`) do not match the code values (`STARTED`/`COMPLETE`, `UPLOAD_SUCCESS`/`UPLOAD_FAILURE`); the interface doc comments should be updated in `entservices-apis`.
- `UploadReport` and `AbortReport` are also invoked from `Dispatch` while `_adminLock` is held; confirm there is no lock-reentrancy risk.
- `Telemetry.conf.in` and `Telemetry.config` differ (`autostart`, `precondition` format); confirm which is authoritative per build system.
- The plugin version (1.2.2), implementation registration (1.0), `Telemetry.md` (1.0.0) and the repository release tag (1.1.6) disagree; confirm which one is the public API version.
- No automated test measures the timing constraints in Performance, and no dedicated security tests exist.
- No file permission is set on `/opt/tmtryoptout`, and `logApplicationEvent` has no length limit; confirm whether either is a requirement.

## References
- `Telemetry.md` (generated API documentation, `entservices-apis` `ITelemetry.h`)
- `Tests/README.md` (running L1 and L2 tests), `.github/workflows/L1-tests.yml`, `.github/workflows/L2-tests.yml`
- https://rdkcentral.github.io/Thunder/

## Change History
- 2026-12-23 - openspec-explore - Initial specification derived from source code and `Telemetry.md`.
- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - openspec-coverage - Added method-level Covered Code, component mapping, examples, performance constraints, threat analysis, versioning scheme and test traceability.
