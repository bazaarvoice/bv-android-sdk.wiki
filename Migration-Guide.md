This guide provides info on updating from previous versions of the BVSDK and Advertising.

## Updating from BVSDK V2 to V3

* If you were previously using version 2 of this SDK, it only supported the Conversations API. If you want to continue to use the Conversations API you will have to follow the [Conversation Wiki Page](./Conversations) instructions, remove old sources, and update your imports.
* The BazaarRequest constructor requiring parameters is now deprecated in favor of the no parameter constructor
* The [Advertising API](https://github.com/bazaarvoice/bv-android-ads-sdk) has changed instantiation, and classpath structure, but the usage and methods are the same. Refer to the [Advertising Wiki Page](./Advertising) for instructions.

## Updating from BVSDK V1 to V2

* The SDK was updated to version 2 on **January, 2013**. If updating from version 1, see the included V2UpdateGuide for information on how to update a project using the old BV Android SDK to version 2.