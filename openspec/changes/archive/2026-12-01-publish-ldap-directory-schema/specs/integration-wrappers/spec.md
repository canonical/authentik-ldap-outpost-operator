## MODIFIED Requirements

### Requirement: `LdapProviderIntegration.update_relation_data()` advertises only reachable endpoints
`LdapProviderIntegration` SHALL wrap `LdapProvider` from
`charmlibs.interfaces.ldap`. Its
`update_relation_data(relation_id, cluster_address, base_dn, bind_dn, password, ldaps_enabled=False, external_host=None, expose_ldap_ingress=False, ingress_domain=None)`
method SHALL call `LdapProvider.update_relations_app_data()` with an
`LdapProviderData` containing `urls`, `ldaps_urls`, `base_dn`, `bind_dn`,
`bind_password`, `starttls=False`, `auth_method="simple"`, and Authentik's
directory metadata fields (`ldap_schema="rfc2307bis"`, `read_only=True`,
`user_filter="(ak-active=TRUE)"`, `user_search_bases=[f"ou=users,{base_dn}"]`,
`user_object_class="user"`, `user_name="cn"`,
`group_search_bases=[f"ou=groups,{base_dn}", f"ou=virtual-groups,{base_dn}"]`,
`group_object_class="group"`, `group_name="cn"`, `group_member="member"`) for
the specified relation ID. Callers SHALL pass arguments by keyword.

Endpoint construction SHALL advertise only endpoints that are actually
reachable:

- `urls` SHALL be `[ldap://<external_host>:<EXTERNAL_LDAP_PORT>]` when
  `expose_ldap_ingress` is enabled and an `external_host` is known, and SHALL
  otherwise be `[ldap://<cluster_address>:<LDAP_PORT>]`. `cluster_address` SHALL
  be the application's Kubernetes Service DNS name, never Traefik's host,
  because Traefik does not expose `LDAP_PORT`.
- `ldaps_urls` SHALL be `[ldaps://<host>:<EXTERNAL_LDAPS_PORT>]` when
  `ldaps_enabled` and a host is known, and SHALL otherwise be an empty list. The
  host SHALL be `ingress_domain` when set, falling back to `external_host`,
  because the LDAPS router matches `HostSNI` on that name.

#### Scenario: Provider data written to relation
- **WHEN** `update_relation_data()` is called with
  `cluster_address="authentik-ldap-outpost.my-model.svc.cluster.local"`, a
  `ldap` relation exists, and `expose_ldap_ingress` is disabled
- **THEN** `LdapProvider.update_relations_app_data()` is called for that relation
  ID with `urls` set to the in-cluster cleartext endpoint and Authentik's
  directory schema, `read_only=True`, `user_filter="(ak-active=TRUE)"`,
  search bases derived from `base_dn`, and user/group attribute overrides

#### Scenario: Search bases reflect configured `base_dn`
- **WHEN** `update_relation_data()` is called with a custom `base_dn` such as
  `"dc=example,dc=org"`
- **THEN** `user_search_bases` is `["ou=users,dc=example,dc=org"]` and
  `group_search_bases` is
  `["ou=groups,dc=example,dc=org", "ou=virtual-groups,dc=example,dc=org"]`

#### Scenario: No LDAPS endpoint is advertised without Traefik
- **WHEN** `ldaps_enabled` is `False`
- **THEN** `ldaps_urls` is an empty list, because no certificate is ever
  provisioned to the container and there is no LDAPS listener to point at
