## Context

Authentik's LDAP outpost serves users under `ou=users,<base_dn>`, groups under `ou=groups,<base_dn>`, and per-user primary virtual groups (`gidNumber == uidNumber`) under `ou=virtual-groups,<base_dn>`. It puts the login username in `cn` (while `uid` holds an internal unique hash), exposes `objectClass` values `user` and `group`, stores group membership DNs in `member`, rejects all LDAP write operations, and still returns deactivated accounts in search results with `ak-active=FALSE`. `charmlibs-interfaces-ldap` 1.2.0 (`canonical/charmlibs#741` / `IAM-2409`) adds flat directory schema and attribute-mapping fields to `LdapProviderData` so consumers like `sssd-operator` do not have to hardcode Authentik's layout.

## Goals / Non-Goals

**Goals:**
- Publish Authentik's exact directory schema, `read_only` flag, active-user filter, user/group search bases, and user/group attribute overrides in `LdapProviderIntegration.update_relation_data()`.
- Derive `user_search_bases` and `group_search_bases` dynamically from the configured `base_dn`.
- Keep the charm backward-compatible with older `ldap` requirers.

**Non-Goals:**
- Exposing host-level login authorization policy (belongs on client charms such as `sssd-operator`).
- Querying the Authentik REST API for schema metadata (all attributes and OU names are fixed constants of Authentik's LDAP outpost).

## Decisions

- **Publish both `ou=groups,<base_dn>` and `ou=virtual-groups,<base_dn>` in `group_search_bases`**: Authentik places each user's primary group (`gidNumber == uidNumber`) under `ou=virtual-groups,<base_dn>`. Publishing only `ou=groups,<base_dn>` breaks primary GID resolution in NSS. Alternative: publishing bare `base_dn`, which searches the entire tree unnecessarily.
- **Publish `user_filter="(ak-active=TRUE)"`**: Key-based SSH logins bypass LDAP bind, so without an active-user filter deactivated Authentik accounts could still log in. Using `user_filter` keeps account-validity filtering separate from host-level access policies.
- **Publish `ldap_schema="rfc2307bis"` with explicit overrides (`user_object_class="user"`, `user_name="cn"`, `group_object_class="group"`, `group_name="cn"`, `group_member="member"`) and `read_only=True`**: Matches Authentik's outpost Go implementation and official SSSD integration guide while explicitly signaling that `MODIFY` / password changes are unsupported.

## Risks / Trade-offs

- **Dependency release ordering**: `pyproject.toml` and `requirements.txt` require `charmlibs-interfaces-ldap>=1.2.0`, so `uv.lock` cannot be refreshed and charm CI cannot pack until `charmlibs-interfaces-ldap` 1.2.0 is published on PyPI.
- **Virtual group name collisions**: If an Authentik group shares a name with a username, searching both `ou=groups` and `ou=virtual-groups` can expose two groups with the same `cn` (inherent to Authentik's virtual-group design).
