This document describes how to manually integrate a Jakarta EE application deployed to Payara with Keycloak.

It assumes that you already have Keycloak installed and a target realm configured. In our case we are targeting the "master" Keycloak instance running on the BCDevExchange's OpenShift platform.

Assuming these prerequisites are met, at the top-level there are two steps:

1. Register the application in Keycloak as a client.
2. Add the Payara OpenID Connect adapter to the application.

# How to register a client application in Keycloak

The instructions below refer to the "FMDB" application, but they can be generalized to other applications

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
6. On the Roles tab, click the Add Role button to create three client roles. Note that this step can also be accomplished with an ETL script:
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

# How to configure a Java EE application deployed to Payara to use Keycloak

Prerequisite: An application “Client” needs to be configured in Keycloak. From Keycloak you need to know the valid redirect URI and the client secret.

To integrate a Java EE application with Keycloak you need two things: 

1. A class annotated with @OpenIdAuthenticationDefinition.
2. An unsecured HTTP GET resource. This could be an unsecured page, a Servlet, a JAX-RS endpoint, etc.

Here is an example of both. Here is the annotation:

```java
package ca.bc.gov.health.security;

import fish.payara.security.annotations.ClaimsDefinition;
import fish.payara.security.annotations.OpenIdAuthenticationDefinition;

@OpenIdAuthenticationDefinition(
        providerURI = "https://localhost:8444/auth/realms/moh-users-realm/",
        clientId = "KeycloakIntegrationExample",
        clientSecret = "b09d7655-6315-44ae-b739-d32289de5b96",
        redirectURI = "https://localhost:8181/KeycloakIntegrationExample/callback",
        scope = {"openid"},
        claimsDefinition = @ClaimsDefinition(callerGroupsClaim = "fmdb_role")
)
public class KeycloakSecurityBean {
  // The class really can be blank. In theory it doesn't matter what class you annotate: it doesn't affect the class itself.
}
```

You can find the Provider URI (also called “auth-server-uri”), client ID (also called “resource”), and client secret on your Keycloak Admin Console at Clients > [Your Client] > Installation > [Any Format]. The “callerGroupsClaim” must match the value you set for the User Client Role mapping when you created the client in Keycloak.

Note that the annotation requires a dependency:

```xml
<dependency>
    <groupId>fish.payara.api</groupId>
    <artifactId>payara-api</artifactId>
    <!-- I think the version number should match the server number, but ideally use the bom file. -->
    <version>5.193</version>
    <scope>provided</scope>
</dependency>
```

And here is an unsecured HTTP GET resource:

```java
package ca.bc.gov.health.security;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/callback")
public class CallbackServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.sendRedirect("index.xhtml");
    }
    
}
```

Note that you may not need this Servlet. I think it's only needed if you don't already have some unsecured resource in your application. The adapter seems to require an unsecured channel to exchange information. (By "unsecured" I mean no authentication required, not that it doesn't use https.)

References:

* Blog post: [OpenID Connect in the Payara Platform 5.183](https://blog.payara.fish/openid-connect-in-the-payara-platform-5.183).
* Payara documentation: [OpenId Connect Client](https://docs.payara.fish/documentation/ecosystem/security-connectors.html).
* Payara documentation: [Payara BOM file](https://docs.payara.fish/documentation/ecosystem/maven-bom.html) to be used instead of specifying payara-api version.