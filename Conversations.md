## Summary

This page describes the configuration in your Android project so you can being to use the Conversations API in your aplications. A more in-depth, step-by-step tutorial is provided in [Conversations Tutorial](Conversations-Tutorial).

### App Gradle - Add dependencies

Include Maven Central repository and add Common and Advertising modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:conversations:3.0.0'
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
                .bazaarEnvironment(BazaarEnvironment.PRODUCTION) //Either staging or production. Use corresponding API key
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


Your app is now configured to use the Conversations API for retrieving and posting product review content.
With the `Conversations` module you will be leveraging `BazaarRequest` and `BazaarParams` subclasses to construct [Bazaarvoice Conversations API](https://developer.bazaarvoice.com/docs/read/conversations) requests. Refer to [Tutorial](Conversations-Tutorial) for detailed implementation.