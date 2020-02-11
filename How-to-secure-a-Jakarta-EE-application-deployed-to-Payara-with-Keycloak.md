This document describes how to secure a Jakarta EE application deployed to Payara with Keycloak.

It assumes that you already have Keycloak installed and a target realm configured. In our case we are targeting the "master" Keycloak instance running on the BCDevExchange's OpenShift platform.

Assuming these prerequisites are met, at the top-level there are two steps:

1. Register the application in Keycloak as a client.
2. Add the Payara OpenID Connect adapter to the application.

# How to register a client application in Keycloak

The instructions below sometimes refer to the "FMDB" application, but they can be generalized to other applications.

1. Go to https://sso-dev.pathfinder.gov.bc.ca/auth/admin/v0t8loh2/console/ in your web browser.
2. Authenticate.
3. Go to Clients.
4. Click the Create button to create a client with these properties:
    1. Client ID: FMDB
    2. Client Protocol: opened-connect
    3.	Root URL: leave blank
5.	On the Settings page, set:
    1. Access Type: confidential
    2. Valid Redirect URIs: https://fmdb-iam-dev.hlth.gov.bc.ca/FMDB/*
6. On the Roles tab, click the Add Role button to create three client roles. Note that this step can also be accomplished with an ETL script (the below are FMDB roles for example):
    1. PSDADMIN
    2. ECOGen
    3. PSDSTAFF
7. On the Mappers tab, click the Create button to create a mapper with these properties:
    1. Name: FMDB Role
    2. Mapper Type: User Client Role
    3. Client ID: FMDB
    4. Token Claim Name: fmdb_role
    5. Claim JSON Type: String
    6. Add to ID token: off
    7. Add to userinfo: off

# How to add the Payara OpenID Connect adapter to the application

Prerequisite: An application “Client” needs to be configured in Keycloak, as described above.

We have implemented a well-documented example here: https://github.com/bcgov/moh-iam/tree/master/keycloak-javaee-example

# Security API

As explained in Payara's documentation linked below, "The Payara API provides a @OpenIdAuthenticationDefinition annotation that creates an authorization mechanism for OpenID Connect support. This works in the same way as other authorization mechanisms in the Java EE Security API." This means that you can continue to use the same Jakarta EE security APIs you are already using: web.xml security-contraints, annotations, and programmatic security. Examples are included in [keycloak-javaee-example](https://github.com/bcgov/moh-iam/tree/master/keycloak-javaee-example).

# References

* Blog post: [OpenID Connect in the Payara Platform 5.183](https://blog.payara.fish/openid-connect-in-the-payara-platform-5.183).
* Payara documentation: [OpenId Connect Client](https://docs.payara.fish/documentation/ecosystem/security-connectors.html).