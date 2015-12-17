## Summary

>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page describes how you configure the BVRecommenationsManager in your iOS project so you can begin to use the funcionality of the BVRecommendations SDK module.

**NOTE:** Make sure you have your API Key and Client ID before configuring the managers!

## Configure the BVRecommendations Module:

### Gradle - Add dependencies
Include Maven Central repository and add Common and Recommendations modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:common:3.0.0'
    compile 'com.bazaarvoice.bvandroidsdk:recommendations:3.0.0'
}
repositories {
    mavenLocal()
}
```

###Java - Extend Application
Create a class that Extends android.app.Application and initialize the SDK
```java
public class BVApplication extends Application {

    @Override
    public void onCreate()
    {
        super.onCreate();
        //initialize BVSDK
        BVSDKImpl.getInstance().initialize(this, "", BazaarEnvironment.production);
    }
}
```
### Objective-C

Include the following headers in your project:

```objective-c
#include <BVSDK/BVRecommendations.h>
#include <BVSDK/BVRecommendationsUI.h>  // Optional only if you are using the BVRecommendationsUI SDK module
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[BVSDKManager sharedManager].apiKeyShopperMarketing = @"YOUR_API_KEY";
[[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
```

##### Set User Information

Once the BVAdvertising module is initialized, you can also set an authenticated user for profile matching. Please refer to [BVSDK User Authentication](BVSDK-UserAuthentication) for steps on how to accomplish this.

This step is not required, however the end-user may recieve trending product recommendations over personalized recommendations.

## Use the BVGetShopperProfile API

At this point you should be able to fetch a shopper profile with product recommendations. Results will be present in a BVShopperProfile model object. 

Here's an example of utilizing the recommendations API:

**Objective-C**

```objective-c
	BVGetShopperProfile *recs = [[BVGetShopperProfile alloc] init];
  
    [recs fetchProductRecommendations:50 withInterest:nil withCompletionHandler:^(BVShopperProfile * _Nullable profile, NSError * _Nullable error) {
        // completion
        if (!error && proilfe){
            // success, we now have the shopper profile recommendations.
        } else {
            // handle error
        }
    }];
```