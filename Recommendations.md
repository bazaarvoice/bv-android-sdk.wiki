## Summary

>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page describes how you configure the Recommendations in your Android Studio project so you can begin to use the funcionality of the Recommendations SDK module.

**NOTE:** Make sure you have your API Key and Client ID before configuring the managers!

## Configure the Recommendations Module:

### App Gradle - Add dependencies
Include Maven Central repository and add Common and Recommendations modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:common:3.0.0'
    compile 'com.bazaarvoice.bvandroidsdk:recommendations:3.0.0'
}
repositories {
    mavenCentral()
}
```

###Java - Extend Application
Create a class that extends android.app.Application and initialize the SDK
```java
public class BVApplication extends Application {

    @Override
    public void onCreate()
    {
        super.onCreate();
        //initialize BVSDK
        BVSDK.init(this, "yourClientId", BazaarEnvironment.production);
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

Use the BVGetShopperProfile API

At this point you should be able to fetch a shopper profile with product recommendations.

Here's an example of utilizing the recommendations API:
```java
//init BVRecommendations with Shopper Marketing API Key
Recommendations recs = new BVRecommendations("YOUR_API_KEY");
recs.getRecommendedProducts(20, new Recommendations.BVRecommendationsCallback() {
    @Override
    public void onSuccess(List<BVProduct> recommendedProducts) {

    }

    @Override
    public void onFailure(Throwable throwable) {

    }
});
```

Refer to Recommendations interface for getting recommendations based on a category id or product id. 