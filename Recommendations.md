## Summary

>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page describes how you configure the BVRecommenationsManager in your iOS project so you can begin to use the funcionality of the BVRecommendations SDK module.

**NOTE:** Make sure you have your API Key and Client ID before configuring the managers!

## Configure the BVRecommendations Module:

### App Gradle - Add dependencies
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

###AndroidManifest - set the name of the class for the application entry and request internet permission
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.sergioazua.bv_android_sdk_2" >
    #.........
    <uses-permission android:name="android.permission.INTERNET" />
    #.........
    <application
        #.........
        android:name=".BVApplication">
        #.........
    </application>
</manifest>
```
