Both the Advertising and Recommendations modules support adding an authenticated user for shopper profile matching.

Once a user is authenticated inside your user login workflow, the user authentication token can be set via the `BVSDK` instance. 

### Example

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to the `BVSDK` instance. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.
  
#### Adding information about the user 
 
The user auth string is an encrypted query string. In the documentation above, `date=2007­0527&userid=ID12345` is used as an example. This is then encrypted/signed appropriately, for security. You should add information (such as identity, demographics) in this query string, for example: `date=2007­0527&userid=ID12345&facebookId=abc123&age=28&gender=female`. Allowed keys are (*userid,age, email, facebookId, gender, twitterId). This information can then be safely passed to the `BVSDK` instance like below:

#### Example Auth String - for testing purposes

This user below interested in "pets", "powersports", "gamefish" and others. See the Contextual Interests section below for further explanation. Following the example above:

```java
BVSDK.getInstance().setUserAuthString(aa05cf391c8d4738efb4d05f7b2ad7ce7573657269643d4f6d6e694368616e6e656c50726f66696c65313226656d61696c3d6a61736f6e406a61736f6e2e636f6d);
```

Once `setUserAuthString` has been called, Bazaarvoice's back-end systems will begin matching data to this user's profile. This process is near real-time, but not instant. The SDK will poll to update the user profile and should reflect the user's interests within seconds.
