## Why

Consumers of the `ldap` relation (such as `sssd-operator`) cannot discover an LDAP server's directory layout, schema, read-only status, or active-user filter from connection details alone. Without these fields, clients must hardcode Authentik's DIT layout and attribute names, breaking compatibility with other LDAP providers. `charmlibs-interfaces-ldap` 1.2.0 adds flat directory schema and attribute-mapping fields to `LdapProviderData`.

## What Changes

- Bump `charmlibs-interfaces-ldap` minimum version to `>=1.2.0` in `pyproject.toml` and `requirements.txt`.
- Populate Authentik's directory schema, read-only capability, active-user filter, user/group search bases (including `ou=virtual-groups`), and user/group attribute mappings in `src/integrations.py` (`LdapProviderIntegration.update_relation_data()`).
- Add unit tests in `tests/unit/test_charm.py` verifying all published directory fields for both default and custom `base_dn` configurations.

## Non-goals

- Do not expose client-specific host authorization policies (such as group-based SSH login filters) from the outpost charm.
- Do not modify `src/charm.py` reconciliation or Authentik REST API provisioning (`src/api_client.py`); all published fields are fixed properties of Authentik's LDAP outpost parameterized by `base_dn`.
- Do not update `uv.lock` with a local path; lockfile regeneration waits until `charmlibs-interfaces-ldap` 1.2.0 is published on PyPI.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `integration-wrappers`: Extend `LdapProviderIntegration.update_relation_data()` to publish Authentik's directory schema, `read_only`, `user_filter`, search bases, and user/group attribute mappings via `LdapProviderData`.

## Impact

- Affected source/config files: `src/integrations.py`, `tests/unit/test_charm.py`, `pyproject.toml`, `requirements.txt`.
- Backward-compatible for existing `ldap` requirers (extra databag keys are ignored by older `charmlibs-interfaces-ldap` versions).
