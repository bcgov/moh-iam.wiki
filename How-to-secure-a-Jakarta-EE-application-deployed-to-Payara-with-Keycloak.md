This document describes how to secure a Jakarta EE application deployed to Payara with Keycloak.

It assumes that you already have Keycloak installed and a target realm configured. In our case we are targeting the "master" Keycloak instance running on the BCDevExchange's OpenShift platform.

Assuming these prerequisites are met, at the top-level there are two steps:

1. Register the application in Keycloak as a Client.
2. Add the Payara OpenID Connect adapter to the application.

# How to register a client application in Keycloak

The Keycloak Client configuration and application configuration must be consistent. For this guide we will register a Client in Keycloak for the [keycloak-javaee-example](https://github.com/bcgov/moh-iam/tree/master/keycloak-javaee-example).

1. Go to the Keycloak Admin Console in your web browser.
2. Authenticate.
3. Go to Clients.
4. Click the Create button to create a client with these properties:
   | Attribute | Value |
   | --------- | ----- |
   | Client ID | `KeycloakIntegrationExample` |
   | Client Protocol | openid-connect |
   | Root URL | leave blank |
5. On the Settings page, set:
   | Attribute | Value |
   | --------- | ----- |
   | Access type | confidential |
   | Valid Redirect URIs | `https://localhost:8181/keycloak-javaee-example/callback`
6. On the Roles tab, click the Add Role button to create client roles. The example has only one role: ADMIN.
7. On the Mappers tab, click the Create button to create a mapper with these properties:
   | Attribute | Value |
   | --------- | ----- |
   | Name | `KeycloakIntegrationExample Role` |
   | Mapper Type | User Client Role |
   | Client ID | `KeycloakIntegrationExample` |
   | Token Claim Name | `groups` (could be customized for readability, e.g. `fmdb_role`) |
   | Claim JSON Type | String |
   | Add to ID token | off |
   | Add to access token | on |
   | Add to userinfo | off |

# How to add the Payara OpenID Connect adapter to the application

Prerequisite: An application Client needs to be registered in Keycloak, as described above.

We have implemented a well-documented example here: https://github.com/bcgov/moh-iam/tree/master/keycloak-javaee-example.

Note: In addition to the standard configuration parameters, the Payara OpenID Connect adapter allows for 'extraParameters' in the @OpenIdAuthenticationDefinition which will be added as query parameters to the url that the user is redirected to. 
Some use cases for query parameters include setting the:
* **kc_idp_hint** a parameter specific to Keycloak which allows the applications to skip the IDP selection page and have the user redirected directly to the IDP login page
* **idps_to_show** a parameter specific to the moh-app-realm Keycloak theme which allows the application to specify which IDP's should be shown on the selection page

# Security API

As explained in Payara's documentation linked below, "The Payara API provides a @OpenIdAuthenticationDefinition annotation that creates an authorization mechanism for OpenID Connect support. This works in the same way as other authorization mechanisms in the Java EE Security API." This means that you can continue to use the same Jakarta EE security APIs you are already using: web.xml security-constraints, annotations, and programmatic security. Examples are included in [keycloak-javaee-example](https://github.com/bcgov/moh-iam/tree/master/keycloak-javaee-example).

# Logout

In addition to invalidating the user's browser session, the logout function should also make a request to the Keycloak end-session endpoint in order to clear the session from Keycloak. 

The user should also be logged out of their IDP (e.g. SiteMinder) session. Currently the Keycloak is unable to invalidate SiteMinder sessions (such as IDIR or BCeID) that are configured as IDPs. [See this GitHub issue for details](https://github.com/bcgov/ocp-sso/issues/4). 
In order to log a user out of SiteMinder you must also call the SiteMinder logout endpoint. 

An example of these implementations can be seen in [LogoutBean.java](https://github.com/bcgov/moh-iam/blob/master/keycloak-javaee-example/src/main/java/ca/bc/gov/health/security/LogoutBean.java).

# References

* Blog post: [OpenID Connect in the Payara Platform 5.183](https://blog.payara.fish/openid-connect-in-the-payara-platform-5.183).
* Payara documentation: [OpenId Connect Client](https://docs.payara.fish/documentation/ecosystem/security-connectors.html).