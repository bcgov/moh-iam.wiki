**Just for critical links that can't easily be Googled. Not a generic list of resources and useful documentation.**

# Keycloak realms

_The realm names were automatically generated, but do not attempt to change them because you will lock everyone out._

Keycloak realms v0t8loh2 `moh_collector` have been successfully created. This realm is used to broker the IDIR and BCeID from the BCDevExchange IDIR and BCeID realms, it is used as an Identity Provider for the MoH Applications Ream within the MoH Keycloak Instance.

Following are links to the realms in Dev, Test and Production environments, only admin user have access: 

1. https://sso-dev.pathfinder.gov.bc.ca/auth/admin/v0t8loh2/console/
2. https://sso-test.pathfinder.gov.bc.ca/auth/admin/v0t8loh2/console/
3. https://sso.pathfinder.gov.bc.ca/auth/admin/v0t8loh2/console/

Keycloak realms evb5nv2r `moh_applications` have been successfully created. This realm is currently not in use.

Following are links to the realms in Dev, Test and Production environments, only admin user have access: 

1. https://sso-dev.pathfinder.gov.bc.ca/auth/admin/evb5nv2r/console/
2. https://sso-test.pathfinder.gov.bc.ca/auth/admin/evb5nv2r/console/
3. https://sso.pathfinder.gov.bc.ca/auth/admin/evb5nv2r/console/

## How to add administrative users

To authorize a new user for administrative access, have them attempt to log in using their IDIR to each realm and environment. This will create the user's account in Keycloak. Then, an existing admin must log in to each realm and authorize the user by going to Users > [New User] > Groups > [Assign the "Realm Administrator" role].

# MoH Keycloak install

We have a business requirement to support an old LDAP server that does not have up-to-date support for TLS. To do this securely while integrating with the Keycloak instances on the OpenShift platform, we installed another instance of Keycloak on an internal network shared with the LDAP server so that we can securely expose the LDAP server as an identity provider.

Credentials on KeePass.

https://common-logon-dev.hlth.gov.bc.ca

# OpenShift

[Openshift Container Platform Admin Console](https://console.pathfinder.gov.bc.ca:8443/console/projects)

# Sharepoint

[IAM Agile Project](https://hlth.sp.gov.bc.ca/sites/HLTH3/DH/FNDdel/Shared%20Documents/Forms/AllItems.aspx?RootFolder=%2Fsites%2FHLTH3%2FDH%2FFNDdel%2FShared%20Documents%2F3%20Health%20Sector%20IDAM%2FIDAM%20Prototypes%20and%20POCs%2FIAM%20Agile%20Project&View=%7B0AFC1FCE%2D4C65%2D41A5%2DACB0%2D32F3AF386B86%7D&)

# Kanban board

[Azure DevOps](https://dev.azure.com/cyrovalente/IAM%20Project)

# BCDevOps

* [DevOps Requests](https://github.com/BCDevOps/devops-requests)
* [Getting Started on the DevOps Platform](https://developer.gov.bc.ca/Getting-Started-on-the-DevOps-Platform/How-to-Request-a-New-OpenShift-Project)