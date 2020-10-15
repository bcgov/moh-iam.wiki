Subsequent SAML logout attempts from an ADFS Identity Provider configured in Keycloak, such as our PHSA IDP, will result in the user remaining authenticated in PHSA (despite seeing a "You have successfully signed out" message) as well as Keycloak, due to a failure to redirect the PHSA user back to the application login page.

# Successful Logout (First Attempt)
When logging in through PHSA the first time

![](images/1-First_PHSA_Login.png)

The first time a PHSA user attempts to logout of 

![](images/2-First_PHSA_Logout.png)

# Unsuccessful Logout (Subsequent Attempts <10 min of First Attempt; Same Browser Window)
During the first logout, a **MSISSignoutProtocol** cookie with an expiry time of 10 minutes is created which can be viewed during the next login attempt (highlighted in red).

![](images/3-Second_PHSA_Login.png)

![](images/4-Second_PHSA_Logout.png)

If the MSISSignoutProtocolcookie is allowed to expire, a successful logout will be performed and a new MSISSignoutProtocol cookie will be created with a expiry time of 10 minutes.