# How to configure Keycloak to synchronize with the MoH LDAP

In the Keycloak **moh_idp** realm, under **User Federation** add a new **ldap provider**.

For anything not listed just leave the defaults.

DEV configuration should be:

Property | Value
------------ | -------------
**Enabled** | On
**Console Display Name** | ldap
**Priority** | 0
**Import Users** | On
**Edit Mode** | Writable
**Sync Registrations** | Off
**Vendor** | Other
**Username LDAP attribute** | uid
**RDN LDAP attribute** | uid
**UID LDAP Attribute** | uid
**User Object Classes** | inetOrgPerson, organizationalPerson
**Connection URL** | ldap://{ldapServerName}:389
**Users DN** | o=HNET,st=BC,c=CA
**Bind Type** | simple
**Enable StartTLS** | off
**Bind DN** | uid={admin_user},o=HNET,st=BC,c=CA
**Bind Credential** | {password}
**Custom User LDAP Filter** | `(objectclass=FMDBUser)` or blank
**Search Scope** | Subtree
**Pagination** | off