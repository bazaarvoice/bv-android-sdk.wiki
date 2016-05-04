The BVSDK for Android comes with a single "kitch-sink" style app demonstrating all functionality of the SDK. In order to run the examples, you just need to have Android studio installed and perform a simple configuration with your API key and Client ID.

Once you have cloned this respository, you can configure and run the example app.

>**NOTE:** If you are running on an emulator, the examples require that Google Play Services is installed.

## Configuring the Examples

1. Open the example app.

   From Android Studio, select **File** > **Open** and choose the repository root.

   [[/imgs/example_app_opened.png]]

1. Add your your API key and client ID.

   Open up `DemoUserConfigurationImpl.java` and add your SDK configuration values in the `REPLACE_ME` text. 

1. Set the envrionment.

   See the value for `BV_ENVIRONMENT` in `DemoUserConfigurationImpl.java` and set the evironment for staging or production.

1. You should now be ready to run!

   [[/imgs/example_app_running.png]]



