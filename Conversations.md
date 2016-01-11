## Summary

This page describes the minimum BVSDK configuration in your iOS project so you can being to use the Conversations API in your aplications.  A more in-depth, step-by-step tutorial is provided in [BVConversations Tutorial](BVConversations-Tutorial).

### App Gradle - Add dependencies

Refer to [Installation](Installation) for full instructions.

Include Maven Central repository and add Common and Advertising modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:common:3.0.0'
    compile 'com.bazaarvoice.bvandroidsdk:Conversations:3.0.0'
}
repositories {
    mavenCentral()
}
```

Your app is not configured to use the Conversations API for retrieving and posting product review content!