# Overview

The BVSDK is comprised of a core SDK (BVCore) and 4 optional SDK modules that can be installed. 

* **Product Recommendations (BVRecommendations) and Recommendations UI (BVRecommendationsUI)** - Provides access to Bazaarvoice product recommendations. It also provides three easy-to-use views to set up product recommendations with low effort.
* **Targeted Advertising (BVAdvertising)** - Provides access to highly targeted advertising, powered by Google Mobile Ads.
* **Conversations (BVConversations)** - Provides access to Bazaarvoice's Conversations platform, to consume and contribute ratings & reviews, questions & answers, photos, videos, user stories, etc.
>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page describes how you configure the Recommendations in your Android Studio project so you can begin to use the funcionality of the Recommendations SDK module.

**NOTE:** Make sure you have your API Key and Client ID before configuring the managers!

## Installation:

### App Gradle - Add dependencies
Include Maven Central repository and add the required Common module. Add other modules as needed to app dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:common:3.0.0' //required
    compile 'com.bazaarvoice.bvandroidsdk:recommendations:3.0.0' //other module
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
        BVSDK bvsdk = new BVSDK.Builder(this)
                .clientId(YOUR_CLIENT_ID)
                .shopperAdvertisingEnvironment(BazaarEnvironment.PRODUCTION)
                .apiKeyShopperAdvertising(YOUR_SHOPPER_ADVERTISING_API_KEY)
                .apiKeyConversations(YOUR_CONVERSATIONS_KEY)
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
