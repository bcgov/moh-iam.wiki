This document describes how to secure a Drupal application with Keycloak

It assumes that you already have Keycloak installed, a target realm configured, a client registered, and, if applicable, client roles created.

Regarding client registration, you can follow the same steps as the [Java guide](https://github.com/bcgov/moh-iam/wiki/How-to-secure-a-Jakarta-EE-application-deployed-to-Payara-with-Keycloak#how-to-register-a-client-application-in-keycloak), but note that this adapter expects the user role to appear in the OpenID userinfo, not in the access token, so toggle "Add to userinfo" on in Keycloak.

Assuming these prerequisites are met, at the top-level there are three steps:

1. Install the MoH Keycloak OpenID and Keycloak Drupal modules.
2. Configure the module.
3. Add a login button.

# OpenID Connect configuration

Install the OpenID Connect and MoH Keycloak Drupal modules. You can use the Update Manager in the Drupal Admin UI or `composer`.

At "Home > Administration > Configuration > Web services", configure the module as follows:
 
| Attribute | Value |
| ------------- | ------------- |
| Client ID | KeycloakIntegrationExample (matches client registration in Keycloak) |
| Client secret | [matches client secret in Keycloak] |
| Keycloak base URL | `https://common-logon-dev.hlth.gov.bc.ca/auth/` |
| Keycloak realm | moh_applications (matches realm name in Keycloak) |
| Authorization endpoint | `https://common-logon-dev.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/auth?idps_to_show=all` |
| Token endpoint | `https://common-logon-dev.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token` |
| UserInfo endpoint | `https://common-logon-dev.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/userinfo` |
| Role attribute name | groups (matches claim name of User Client Role in Keycloak) |

![image](https://user-images.githubusercontent.com/1767127/75281100-82a03c80-57c3-11ea-8708-f364c696ae2a.png)

# Adding a login button

You can add an OpenID Connect login button using the Drupal Admin UI. Go to "Structure > Block layout", click the "Place block" button, and choose the "OpenID Connect login" block.

# Testing log in

1. Open [http://localhost/user/login](http://localhost/user/login) in your browser.
2. Click the "Login with Keycloak" button, which redirects your browser to a Keycloak login page.
3. Enter credentials for an existing user registered in Keycloak.
4. Your browser will redirect to Drupal, which will display a message which reads "Thank you for applying for an account. Your account is currently pending approval by the site administrator."
5. Log in to Drupal as an administrator, go to "People", click the "Edit" button of the user you tried to log in as, and activate the account. You can also check the "Connected Accounts" tab of that user to see that the account is "connected" to Keycloak. There is a "Disconnect from Keycloak" button there.
6. Finally, log in as the new user and is redirected to a basic user profile page at [http://localhost/user/8](http://localhost/user/8).

Note: For some reason loading Keycloak from "host.docker.internal" takes a very long time, about 30 seconds. It's irritating, but the problem only exists for this Docker-based Windows development environment.

# Roles

Enabling role mapping allows roles to be managed in Keycloak instead of Drupal. To use role mapping, you just need to specify the role attribute name in the OpenID configuration. Then, when a user logs in, the MoH Keycloak module will get the user's claims (from OIDC UserInfo) and assign all roles it finds there to the Drupal user.

Role mapping has some behaviours you should be aware of:
* All of the user's current roles in Drupal are _replaced_ by the Keycloak roles. This means that the user's existing roles are removed.
* An exception to the above is the Administrator role. If the user has the Administrator role, it will be not be removed.
* Roles will be updated every time the user logs in.
* Roles must already exist in Drupal. If the Keycloak user has roles that Drupal doesn't recognize, the role will not be created or assigned.

# Issues

* Log out is not working. If a user logs out in Drupal, they are not logged out in Keycloak. This means that when they click the Log In button again, they will be automatically authenticated without reentering their credentials.