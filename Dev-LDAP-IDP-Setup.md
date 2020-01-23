### Configuring KeyCloak to Synch with the MoH LDAP

The MoH LDAP has a custom configuration and therefore requires some specific configuration to connect with it for user federation.

In the KeyCloak **moh_idp** realm, under **User Federation** add a new **ldap provider**.\
*For anything not listed just leave the defaults

DEV Configuration should be:

**Enabled**: On\
**Console Display Name** : ldap\
**Priority**: 0\
**Import Users**: On\
**Edit Mode**: Writable\
**Sync Registrations** : Off\
**Vendor**: Other\
**Username LDAP attribute** : uid\
**RDN LDAP attribute** : uid\
**User Object Classes**: inetOrgPerson, organizationalPerson\
**Connection URL** : ldap://{ldapServerName}:389\
**Users DN**: o=HNET,st=BC,c=CA\
**Bind Type**: simple\
**Enable StartTLS**: off\
**Bind DN**: uid={admin_user},o=HNET,st=BC,c=CA\
**Bind Credential** : {password}\
**Custom User LDAP Filter** : blank if you want all users, or a query like `(objectclass=FMDBUser)` to import the users of a single application\
**Search Scope** : Subtree\
**Pagination** : off