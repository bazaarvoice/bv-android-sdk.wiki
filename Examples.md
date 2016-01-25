The provided module is ready to run after it has been configured. The app will provide working examples of each BVSDK component and the source code can be found within their respective packages.

## Configuring the Examples

1. Make sure that you open the project using Android Studio.

1. You will need an emulator with API version 15 or greater. For full functionality the emulator should have Google Play Services installed. 
 
1. Provided are two build Flavors. 

    One for internal testing which will hit the BV staging environment which you will need your staging API Key and other staging info. You will configure `BvUserComponentImpl` which can be found at `/app/src/internal/java/com/example/bazaarvoice/bv_android_sdk/di`
   
    The other for release which will hit the BV production environment which you will need your production API Key and other production info.  You will configure `BvUserComponentImpl` which can be found at `/app/src/production/java/com/example/bazaarvoice/bv_android_sdk/di`.

    When you run the app you can quickly switch between build variants so that the BVSDK uses either of the two configurations.

1. App module is ready to be run.

## Sample Project

The examples are located in their respective package within /app/src/main/java/com/example/bazaarvoice/bv_android_sdk:

| Package | BV Module | Summary |
| ------------ | ------------- | ---------------------------------------------------------- |
| ads| Advertising | The example shows how you can utilize the Bazaarvoice network to provide targeting advertising to your customers. |
| conversations | Conversations | Covers all the baseline method calls and their responses. It’s a good way for developers see the all the requests and responses of the SDK out of the box. |
| browseproducts | Conversations | Illustrates using the Bazaarvoice iOS SDK to query, browse and display ratings and reviews for products. |
| recommendations | Recommendations | This examples show how you can get product recommendations for a user. |


