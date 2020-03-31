This document describes how to secure a Drupal application with Keycloak.

It assumes that you already have Keycloak installed, a target realm configured, a client registered, and, if applicable, client roles created.

(Regarding client registration, you can follow the same steps as the [Java guide](https://github.com/bcgov/moh-iam/wiki/How-to-secure-a-Jakarta-EE-application-deployed-to-Payara-with-Keycloak#how-to-register-a-client-application-in-keycloak), but note that this adapter expects the user role to appear in the OpenID Connect userinfo, not in the access token, so toggle "Add to userinfo" on in Keycloak.)

Assuming these prerequisites are met, at the top-level there are three steps:

1. Install [the OpenID Connect module](https://www.drupal.org/project/openid_connect/releases/8.x-1.0-beta5).
1. Install [the MoH Keycloak Drupal module](https://github.com/bcgov/moh-iam/tree/master/keycloak-drupal-module).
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
| Authorization endpoint | `https://common-logon-dev.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/auth?idps_to_show=all` ([idps_to_show documentation](https://github.com/bcgov/moh-iam/tree/master/keycloak-themes)) |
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
5. Log in to Drupal as an administrator, go to "People", click the "Edit" button of the user you tried to log in as, and activate the account. You can also check the "Connected Accounts" tab of that user to see that the account is "connected" to Keycloak.
6. Finally, log in as the new user and is redirected to a basic user profile page at [http://localhost/user/8](http://localhost/user/8).

# Software versions used in test environment

- Windows 10
- Docker Desktop - Community, version 2.1.0.5
- Drupal 8 using ddev version v1.13.0
- [OpenID Connect Drupal module](https://www.drupal.org/project/openid_connect), version 8.x-1.0-beta5
- Keycloak 8.0.1 on OpenJDK 11

# Links

* [The MoH Keycloak module source code](https://github.com/bcgov/moh-iam/tree/master/keycloak-drupal-module).
* The MoH Keycloak module is forked from [the Keycloak module on Drupal.org](https://www.drupal.org/project/keycloak) with links to the OpenID module.
* The MoH Keycloak module depends on [the OpenID Connect module on Drupal.org](https://www.drupal.org/project/openid_connect).
dependency, source code, documentation, and issues.