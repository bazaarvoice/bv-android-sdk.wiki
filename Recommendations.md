## Summary

>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page describes how you configure the Recommendations in your Android Studio project so you can begin to use the funcionality of the Recommendations SDK module.

**NOTE:** Make sure you have your API Key and Client ID before configuring the managers!

## Configure the Recommendations Module:

### App Gradle - Add dependencies

Refer to [Installation](Installation) for full instructions.

Include Maven Central repository and add Common and Advertising modules to dependencies
```gradle

dependencies {
    compile 'com.bazaarvoice.bvandroidsdk:common:3.0.0'
    compile 'com.bazaarvoice.bvandroidsdk:recommendations:3.0.0'
}
repositories {
    mavenCentral()
}
```

## Use the Recommendations API

#### Create a Recommendations sdk instance

```java
//init Recommendations
Recommendations recs = new BVRecommendations();
```

#### Set User Information

Once a Recommendations instance has been created, you can also set an authenticated user for profile matching. Please refer to [User Authentication](User-Authentication) for steps on how to accomplish this.

This step is not required, however the end-user may receive trending product recommendations over personalized recommendations.

To set authenticated user call setUserWithAuthString on you Recommendations instance

```java
BVSDK.getInstance().setUserAuthString(aa05cf391c8d4738efb4d05f7b2ad7ce7573657269643d4f6d6e694368616e6e656c50726f66696c65313226656d61696c3d6a61736f6e406a61736f6e2e636f6d);
```

#### Get Recommendations

At this point you should be able to fetch a shopper profile with product recommendations.

Here's an example of utilizing the recommendations API:
```java
//init BVRecommendations with Shopper Marketing API Key
recs.getRecommendedProducts(20, new Recommendations.BVRecommendationsCallback() {
    @Override
    public void onSuccess(List<BVProduct> recommendedProducts) {

    }

    @Override
    public void onFailure(Throwable throwable) {

    }
});
```

Refer to Recommendations interface for getting recommendations based on a **categoryId** or **productId**. 