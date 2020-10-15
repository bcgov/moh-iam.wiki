Subsequent SAML logout attempts from an ADFS Identity Provider configured in Keycloak, such as our PHSA IDP, will result in the user remaining authenticated (despite seeing a "You have successfully signed out" message) and will fail to redirect the user back to the application login page.

# Successful Logout (First Attempt)
![](images/1-First_PHSA_Login.png)

![](images/2-First_PHSA_Logout.png)

# Unsuccessful Logout (Subsequent Attempts within 10 min of Last Successful Attempt)
![](images/3-Second_PHSA_Login.png)

![](images/4-Second_PHSA_Logout.png)

If the **MSISSignoutProtocol** cookie is allowed to expire, a successful logout will be performed and a new MSISSignoutProtocol cookie will be created with a 10 minute expiry.