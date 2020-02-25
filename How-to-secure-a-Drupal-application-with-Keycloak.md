This document describes how to secure a Drupal application with Keycloak
# Test environment

I tested with:

- Windows 10
- Docker Desktop - Community, version 2.1.0.5
- Drupal 8 using Docker image ricardoamaro/drupal8 (listed on [drupal.org](https://www.drupal.org/docs/develop/local-server-setup/docker-development-environments))
- [OpenID Connect Drupal module](https://www.drupal.org/project/openid_connect), version 8.x-1.0-beta5
- [Keycloak Integration Drupal module](https://www.drupal.org/project/keycloak), version 8.x-1.3
- Keycloak 8.0.1 on OpenJDK 11

Keycloak and Docker/Drupal were run locally on the same host. A client was configured in Keycloak.

# OpenID Connect configuration

I manually installed the Drupal modules using the Update Manager in the Drupal Admin UI. I configured the module as follows:

- Client ID: KeycloakIntegrationExample (matches client registration in Keycloak)
- Client secret: [matches client secret in Keycloak]
- Keycloak base URL: http://localhost:8081/auth
- Keycloak realm: moh-users-realm (matches realm name in keycloak)
- Authorization endpoint: http://host.docker.internal:8081/auth/realms/moh-users-realm/protocol/openid-connect/auth?david=hi
- Token endpoint: http://host.docker.internal:8081/auth/realms/moh-users-realm/protocol/openid-connect/token
- UserInfo endpoint: http://host.docker.internal:8081/auth/realms/moh-users-realm/protocol/openid-connect/userinfo

I used host.docker.internal to enable Drupal to reach Keycloak running on localhost (it's a Docker for Windows feature, and you can read about it at [docs.docker.com](https://docs.docker.com/docker-for-windows/networking/#use-cases-and-workarounds)). I needed to add "127.0.0.1 host.docker.internal" to my Windows hosts file because OpenID Connect uses browser redirects to handle authentication.

# Adding a login button

I added an OpenID Connect login button using the Drupal Admin UI. I went to "Structure > Block layout", clicked the "Place block" button, and chose the "OpenID Connect login" block.

# Testing Keycloak integration

1. I opened [http://localhost/user/login](http://localhost/user/login) in my browser.
2. I clicked the "Login with Keycloak" button, which redirected my browser to a Keycloak login page.
3. I entered credentials for an existing user registered in Keycloak.
4. My browser was redirected to Drupal, which displayed a message which read "Thank you for applying for an account. Your account is currently pending approval by the site administrator."
5. I logged in to Drupal as an administrator, went to "People", clicked the "Edit" button of the user I just tried to log in as, and activated the account. I also checked the "Connected Accounts" tab of that user to see that the account was "connected" to Keycloak. I noticed that there is a "Disconnect from Keycloak" button there.
6. I then logged in as the new user and was redirected to a basic user profile page at [http://localhost/user/8](http://localhost/user/8).

Note: For some reason loading Keycloak from "host.docker.internal" takes a very long time, about 30 seconds. It's irritating, but I think it's a problem isolated to this exact set-up.

# User claims mapping