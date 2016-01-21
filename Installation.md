# Overview

The BVSDK is comprised of 3 SDK modules that can be installed. 

* **Product Recommendations (Recommendations)** - Provides access to Bazaarvoice's product recommendations.
* **Targeted Advertising (Advertising)** - Provides access to highly targeted advertising, powered by DoubleClick for Publishers.
* **Conversations (Conversations)** - Provides access to Bazaarvoice's Conversations platform, to consume and contribute ratings & reviews, questions & answers, photos, videos, user stories, etc.
>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

## Installation:

This page describes how you configure the Recommendations and Conversations modules in your Android Studio project.

**NOTE:** Make sure you have your API Keys and Client ID before configuring the components!

### App Gradle - Add dependencies
Include Maven Central repository and add BVSDK modules as needed to app dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:recommendations:3.0.0' //desired module
    compile 'com.bazaarvoice.bvandroidsdk:conversations:3.0.0' //desired module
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
                .clientId(YOUR_CLIENT_ID) //Required
                .bazaarEnvironment(BazaarEnvironment.PRODUCTION) //Either staging or production. Use corresponding API keys
                .apiKeyShopperAdvertising(YOUR_SHOPPER_ADVERTISING_API_KEY) //Required for Recommendations & Ads
                .apiKeyConversations(YOUR_CONVERSATIONS_KEY) //Required for Conversations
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
