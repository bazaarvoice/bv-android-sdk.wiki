Both the Advertising and Recommendations modules support adding an authenticated user for shopper profile matching.

Once a user is authenticated inside your user login workflow, the user authentication token can be set via an `Ads` or `Recommendations` instance. 

### Example - using Ads

We will be using the `Ads` module as an example below:

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to an `Ads` instance. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.
  
#### Instantiating the Ads SDK

The Ads SDK must be instantiated with your valid Bazaarvoice Shopper Advertising API key. For optimal performance manage a single instance at a time. Below is an example of how to instantiate the Ads component:

```java
import com.bazaarvoice.bvandroidsdk.Ads;

public class MainActivity extends Activity {
    Ads ads;

@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ads = new BVAds("YOUR_API_KEY");
    }
}
```

#### Adding information about the user 
 
The user auth string is an encrypted query string. In the documentation above, `date=2007­0527&userid=ID12345` is used as an example. This is then encrypted/signed appropriately, for security. You should add information (such as identity, demographics) in this query string, for example: `date=2007­0527&userid=ID12345&facebookId=abc123&age=28&gender=female`. Allowed keys (*userid,age, email, facebookId, gender, twitterId) are defined in `SomeFile.java`. This information can then be safely passed to an Ads instance like below:

#### Example Auth String - for testing purposes

This user below interested in "pets", "powersports", "gamefish" and others. See the Contextual Interests section below for further explanation. Following the example above:
```java
ads.setUserWithAuthString(aa05cf391c8d4738efb4d05f7b2ad7ce7573657269643d4f6d6e694368616e6e656c50726f66696c65313226656d61696c3d6a61736f6e406a61736f6e2e636f6d);
```
Once `setUser` has been called, Bazaarvoice's back-end systems will begin matching data to this user's profile. This process is near real-time, but not instant. The SDK will poll to update the user profile and should reflect the user's interests within seconds.
