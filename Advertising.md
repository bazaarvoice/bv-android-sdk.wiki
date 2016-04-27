## Summary

The Advertising module allows use of Bazaarvoice's powerful shopper segment data with Google Mobile Ads. The BVAdvertising is architected so that you can use all aspects of the [DFP (Doubleclick For Publishers) SDK](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start) easily, with Bazaarvoice's shopper segment functionality built in.

### App Gradle - Add dependencies

Include Maven Central repository and add Common and Advertising modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:advertising:3.2.0'
    compile 'com.google.android.gms:play-services-ads:8.4.0'
}
repositories {
    mavenCentral()
}
```
  
###Java - Extend Application
Create a class that extends android.app.Application and initialize the SDK using its builder. Full list of build options are found in `BVSDK.java`

```java
public class BVApplication extends Application {

    @Override
    public void onCreate(){
        super.onCreate();

        // Builder used to initialize the Bazaarvoice SDKs
        BVSDK bvsdk = new BVSDK.Builder(this, YOUR_CLIENT_ID)
                .bazaarEnvironment(BazaarEnvironment.PRODUCTION) //Either staging or production. Use corresponding API key
                .apiKeyShopperAdvertising(YOUR_SHOPPER_ADVERTISING_API_KEY) //Required for Ads
                .logLevel(BVLogLevel.INFO)
                .build();
    }
}
```

###AndroidManifest - set the name of the class for the application entry and request internet permission
```xml   
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".BVApplication">
    </application>
```

### Instantiating the Ads SDK

The Ads SDK must be instantiated with your valid Bazaarvoice Shopper Advertising API key which you provided when BVSDK was built. Below is an example of how to instantiate the Ads component:

```java
import com.bazaarvoice.bvandroidsdk.Ads;

public class MainActivity extends Activity {
    Ads ads;

@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ads = new BVAds();
    }
}
```
### Set User Information

Once a user is authenticated inside your user login workflow, set user information on your `Ads` instance. 

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to the `BVSDK` instance. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.

### Adding information about the user 
 
The user auth string is an encrypted query string. In the documentation above, `date=2007­0527&userid=ID12345` is used as an example. This is then encrypted/signed appropriately, for security. You should add information (such as identity, demographics) in this query string, for example: `date=2007­0527&userid=ID12345&facebookId=abc123&age=28&gender=female`. Allowed keys (*userid, age, email, facebookId, gender, twitterId). This information can then be safely passed to the BVSDK instance like below:

```java
BVSDK.getInstance().setUserAuthString("USER_AUTH_STRING");
```
Once `setUserAuthString` has been called, Bazaarvoice's back-end systems will begin matching data to this user's profile. This process is near real-time, but not instant. The SDK will poll to update the user profile and should reflect the user's interests within seconds.

---
## Implementation  
Users of this SDK are asked to implement ads using [DFP's SDK for Android](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start). Contact Bazaarvoice about serving ads in your app to get everything properly set up in DFP. Once ads are implemented, continue on below:

Adding targeting data to your advertisements is simple. For every `PublisherAdRequest.Builder` that you use, call the `addCustomTargeting` method as follows:
```java
...
PublisherAdRequest.Builder publisherAdRequest = new PublisherAdRequest.Builder();
Map<String, String> targetingKeywords = BVAds.getCustomTargeting();
for (Map.Entry<String, String> entry : targetingKeywords.entrySet()) {
    publisherAdRequest.addCustomTargeting(entry.getKey(), entry.getValue());
}
...
```  
This sends along necessary information to DFP to properly target ads for that user.

#### Upgrading from old versions of BVSDK
Previously, DFP's SDK was included with the BVSDK, and users were asked to use BVSDK methods, like using `bvAds.getTargetedAdRequest()` instead of `new PublisherAdRequest.Builder()`. However, we've simplified this process greatly.  
Now, users of Bazaarvoice Advertising are asked to implement DFP ads on their own, following their [excellent documentation](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start).  
After ads are implemented and working well, adding in targeting information is a one-line change, described above.  

Specifically, once you upgrade your BVSDK installation:  
* Change `getTargetedAdLoader(context, adUnitId)` to `new AdLoader.Builder(context, adUnitId)`  
* Change `getTargetedAdRequest()` to `new PublisherAdRequest.Builder()`  
* Change `getTargetedInterstitialAd(context, adUnitId)` to `PublisherInterstitialAd interstitialAd = new PublisherInterstitialAd(context); interstitialAd.setAdUnitId(adUnitId);`
* Change `getTargetedAdView(context, adUnitId)` to `PublisherAdView bannerAd = new PublisherAdView(context); bannerAd.setAdUnitId(adUnitId);`

---
### Contextual Interests

BVAdvertising is structured around categories that products belong to. The list is fully defined in `ContextualInterests.java`. It is split into two tiers, with about 30 *tier one* categories, all with multiple sub-categories (*tier two*).  
For example, the Women's dresses section of a Target store would correspond to:
* *tier one:* `TierOneApparelAndAccessories`
* *tier two:* `TierTwoApparelAndAccessoriesWomensDresses`  

Similarly, the Television section of a BestBuy store would correspond to:
* *tier one:* `TierOneConsumerElectronics`
* *tier two:* `TierTwoConsumerElectronicsTelevisions`  

**NOTE:** All *tier two* categories are extensions of their *tier one* category names. Contextual Interest categories are used while sending location information to BVAdvertising, as defined below.

---

### Ads + User Location

Ads provides many ways to integrate location data into a shopper's profile.  
All location related methods can be found in `Ads.java`, but a couple notes:
* **All location methods have `contextualTier1` and `contextualTier2` parameters. This allows you to send all location->interest mapping information available to Ads in order to give the shopper the best profile possible.** See `ContextualInterests.java` for a generated list of Contextual Tier 1 and Tier 2 strings.
* We define methods that correlate strongly to `LocationListener` interface methods -- and provide an example usage within `LocationManagerExmaple.java'. 
* We also define methods that correlate strongly to Gimbal `PlaceEventListener` interface methods. Similarly, we provide an example usage within `GimbalExample.java`.  

---