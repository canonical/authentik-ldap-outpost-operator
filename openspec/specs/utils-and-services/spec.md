# utils-and-services Specification

## Purpose

This specification defines the shared helper modules, environment configurations, and service interaction abstractions (`src/utils.py`, `src/services.py`, `src/env_vars.py`, and `src/configs.py`). It aligns these files with platform-wide conventions used across `authentik-server` and `tenant-service` to maximize copy-paste reuse and eliminate legacy scaffold code.

### Design Decisions
- **Legacy Scaffold Cleanup (`src/utils.py`)**: Removes unreferenced boilerplate helpers (e.g. `condition_factory`, `database_integration_exists`, `leader_unit`) to expose only the critical reconciliation check utilities: `container_connectivity()`, `server_info_integration_exists()`, and the aggregated guard list `NOOP_CONDITIONS`.
- **Workload Management Alignment (`src/services.py`)**:
  - Enforces that the underlying container service starts as `"disabled"` in the Pebble layer to prevent race conditions before configuration is fully rendered and planned.
  - Standardizes service plan application, choosing `start()` or `replan()` appropriately depending on the workload's active execution state.
- **Type-Safe Environment & Configuration Mapping**: Defines a canonical `EnvVars` type-alias inside `src/env_vars.py` and implements `to_env_vars()` inside `src/configs.py` to support safe, declarative configuration mapping via the `EnvVarConvertible` protocol.

## Requirements
### Requirement: `utils.py` contains only `container_connectivity`, `server_info_integration_exists`, and `NOOP_CONDITIONS`
`src/utils.py` SHALL define `container_connectivity(charm) -> bool`, `server_info_integration_exists(charm) -> bool`, and `NOOP_CONDITIONS = (container_connectivity, server_info_integration_exists)`, removing legacy helpers (`condition_factory`, `database_integration_exists`, `leader_unit`).

#### Scenario: container_connectivity returns False when not connected
- **WHEN** the container cannot connect
- **THEN** `container_connectivity(charm)` returns `False`

#### Scenario: NOOP_CONDITIONS contains exactly the two conditions
- **WHEN** `NOOP_CONDITIONS` is inspected
- **THEN** it contains `container_connectivity` and `server_info_integration_exists`

### Requirement: `WorkloadService` provides lifecycle helpers
`services.py` SHALL define `WorkloadService(unit)` with `version` (`/ldap version` via Pebble exec), `set_version()`, `open_port()` (TCP `LDAP_PORT` only), `is_running()` (service running and `PEBBLE_READY_CHECK_NAME` UP), and `is_failing()` (service running and check DOWN).

#### Scenario: open_port opens only the container's cleartext LDAP port
- **WHEN** `open_port()` is called
- **THEN** TCP port 3389 is opened on the unit
- **AND** no other port is opened: 636 is a Traefik entrypoint with no listener
  behind it in the container, and 9300 must stay off the Kubernetes Service
  because the metrics endpoint is unauthenticated

#### Scenario: is_running returns False when check is DOWN
- **WHEN** the service is running but the health check is DOWN
- **THEN** `is_running()` returns `False`

### Requirement: `PebbleService` uses `startup: "disabled"` and `render_pebble_layer()`
`AuthentikLdapWorkload.build_layer()` SHALL set `startup: "disabled"`. `PebbleService` SHALL expose `render_pebble_layer(*env_var_sources)` merging `DEFAULT_CONTAINER_ENV` with each source's `to_env_vars()`, and `plan(layer)` to add the layer, `start()` or `replan()` the service, and raise `PebbleError` on failure.

#### Scenario: startup is disabled
- **WHEN** `render_pebble_layer()` is called
- **THEN** the returned layer has `startup: "disabled"` for the service

### Requirement: `env_vars.py` uses `EnvVars` TypeAlias and removes `EnvVarMerger`
`env_vars.py` SHALL define `EnvVars: TypeAlias = Mapping[str, Union[str, bool]]`, update `EnvVarConvertible.to_env_vars()` to return `EnvVars`, and remove `EnvVarMerger`. `DEFAULT_CONTAINER_ENV` SHALL contain the base env vars for the workload (`AUTHENTIK_INSECURE`, placeholder `AUTHENTIK_HOST`, `AUTHENTIK_TOKEN`, `AUTHENTIK_LOG_LEVEL`).

#### Scenario: Default env vars are defined
- **WHEN** `DEFAULT_CONTAINER_ENV` is inspected
- **THEN** it includes `AUTHENTIK_INSECURE`, `AUTHENTIK_HOST`, `AUTHENTIK_TOKEN`, and `AUTHENTIK_LOG_LEVEL`

### Requirement: `configs.py` implements `to_env_vars()`
`CharmConfig` SHALL implement `to_env_vars() -> EnvVars` returning:
- `"AUTHENTIK_LOG_LEVEL": self._config.get("log_level", "info")`
- `"HTTP_PROXY": self._config.get("http_proxy", "")`
- `"HTTPS_PROXY": self._config.get("https_proxy", "")`
- `"NO_PROXY": self._config.get("no_proxy", "")`

The existing `log_level` property and `is_valid()` method SHALL be removed (superseded by `to_env_vars()`).

#### Scenario: to_env_vars returns log level env var
- **WHEN** `CharmConfig({"log_level": "debug"}).to_env_vars()` is called
- **THEN** `AUTHENTIK_LOG_LEVEL` equals `"debug"`

