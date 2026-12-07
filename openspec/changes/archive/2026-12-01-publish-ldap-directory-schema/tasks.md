## 1. Dependency Update

- [x] 1.1 Update `charmlibs-interfaces-ldap` minimum version to `>=1.2.0` in `pyproject.toml` and `requirements.txt`, and lock `1.2.0` in `uv.lock`

## 2. LDAP Provider Integration

- [x] 2.1 Update `LdapProviderIntegration.update_relation_data()` in `src/integrations.py` to populate Authentik's `ldap_schema`, `read_only`, `user_filter`, `user_search_bases`, `user_object_class`, `user_name`, `group_search_bases`, `group_object_class`, `group_name`, and `group_member` fields

## 3. Unit Tests

- [x] 3.1 Update `tests/unit/test_charm.py` to assert all published directory schema fields for both default and custom `base_dn` configurations
