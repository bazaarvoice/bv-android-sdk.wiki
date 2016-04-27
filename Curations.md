## Bazaarvoice Curations

Harness a wealth of social media content tailored for your marketing needs, and display it right where it can go to work delivering engagement, trust, and conversion: your Android app.

## Summary

This page describes how to configure your Android Studio project so you can begin to use the Curations SDK module.

**NOTE:** Make sure you have your Curations API Key and Client ID before initializing the BVSDK!

## Install the SDK

### App Gradle - Add dependencies

Include Maven Central repository and add Common and Advertising modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:curations:4.0.0'
}
repositories {
    mavenCentral()
}
```

## Configure the Curations Module:

### Extend Application
Create a class that extends `android.app.Application` and initialize the SDK using its builder. Full list of build options are found in `BVSDK.java`

```java
public class BVApplication extends Application {

    @Override
    public void onCreate(){
        super.onCreate();

        // Builder used to initialize the Bazaarvoice SDKs
        BVSDK bvsdk = new BVSDK.Builder(this, YOUR_CLIENT_ID)
                .bazaarEnvironment(BazaarEnvironment.PRODUCTION) //Either staging or production. Use corresponding API keys
                .apiKeyCurations(YOUR_CURATIONS_API_KEY) //Required for Curations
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

## Using the Curations Module

Once you have installed and configures the Curations Module you can visit 

* [Curations Display](./Curations-Display) to learn how to get and display Curations Content which also has an [Example Application](./Example-Application) that can be used as a quick start guide. 

* [Curations Post](./Curations-Post) to learn how to post content to Curations.