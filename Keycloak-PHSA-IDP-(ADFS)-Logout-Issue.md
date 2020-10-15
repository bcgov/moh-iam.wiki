Subsequent SAML logout attempts from an ADFS Identity Provider configured in Keycloak, such as our PHSA IDP, may result in the user remaining authenticated in PHSA as well as Keycloak, due to a failure to redirect the PHSA user back to the application login page.

# Examples

## Successful Logout - First Attempt (New Browser Window)
When logging in to our application as a PHSA user for the first time in a new browser window, there is no presence of a **MSISSignoutProtocol** cookie,

![](images/1-First_PHSA_Login.png)

After logging out of our application, the PHSA user is redirected to the application login page, as expected, with the user being successfully logged out of both PHSA and Keycloak. However, a **MSISSignoutProtocol** cookie with an expiry time of 10 minutes is created, which can be viewed during the next login attempt for a PHSA user (provided the browser window has not been closed),

![](images/2-First_PHSA_Logout.png)

If the PHSA user closes their browser window at this point, they will not have issues on subsequent logout attempts.

## Successful Logout - Subsequent Attempts (Same Browser Window; > 10 min of Last Successful Logout Attempt)
When logging in to our application as a PHSA user in subsequent attempts with the same browser window, the **MSISSignoutProtocol** cookie is present,

![](images/3-Second_PHSA_Login.png)

If the **MSISSignoutProtocol** cookie is allowed to expire and it is not present when logging out, a successful logout will be performed and a new cookie will be created with a expiry time of 10 minutes,

![](images/2-First_PHSA_Logout.png)

If the PHSA user closes their browser window at this point, they will not have issues on subsequent logout attempts.

## Unsuccessful Logout - Subsequent Attempts (Same Browser Window; < 10 min of Last Successful Logout Attempt)
When logging in to our application as a PHSA user in subsequent attempts with the same browser window, the **MSISSignoutProtocol** cookie is present,

![](images/3-Second_PHSA_Login.png)

If the **MSISSignoutProtocol** cookie has yet to expire and it is present when logging out, the PHSA user remains authenticated in PHSA (despite seeing a _"You have successfully signed out"_ message; confirmed by the still present **MSISAuth\*** cookies) as well as Keycloak, due to a failure to redirect the PHSA user back to the application login page,

![](images/4-Second_PHSA_Logout.png)

If the PHSA user closes their browser window at this point, they may continue to have issues on subsequent logout attempts as the **MSISAuth\*** cookies have not been handled.

# References

* Stack Overflow Post: [How to fix SLO with passport-saml that works on first logout but not on subsequent logouts](https://stackoverflow.com/a/61059885).
* Stack Overflow Post: [ADFS 3.0 Single Sign Out with Relying Party STS](https://stackoverflow.com/a/41149627).
* Microsoft TechNet Post:  [SAML Logout problem](https://social.technet.microsoft.com/Forums/en-US/1bf203f4-c71c-4d50-8d54-8f4e1982ccae/saml-logout-problem?forum=ADFS).