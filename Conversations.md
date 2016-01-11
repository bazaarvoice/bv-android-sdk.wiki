## Summary

This page describes the configuration in your Android project so you can being to use the Conversations API in your aplications. A more in-depth, step-by-step tutorial is provided in [BVConversations Tutorial](BVConversations-Tutorial).

### App Gradle - Add dependencies

Refer to [Installation](Installation) for full instructions.

Include Maven Central repository and add Common and Advertising modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:common:3.0.0'
    compile 'com.bazaarvoice.bvandroidsdk:conversations:3.0.0'
}
repositories {
    mavenCentral()
}
```

Your app is now configured to use the Conversations API for retrieving and posting product review content.
With the `Conversations` module you will be leveraging `BazaarRequest` and `BazaarParams` subclasses to construct Bazaarvoice Conversations API calls which can be found [here](https://developer.bazaarvoice.com/docs/read/conversations)  