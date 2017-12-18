Dear Google Code-in participant, this page covers the basics that you need to know to dive in Kiwix for Android hacking.

To to compile the the app for the first time please read the [README and follow its instructions](https://github.com/kiwix/kiwix-android/blob/master/README.md)

Before contributing to our project, please have a look at [these instructions](https://github.com/kiwix/kiwix-android/blob/master/CONTRIBUTING.md).

**Be sure to select `kiwixDebug` as your buildVariant in the bottom left of Android Studio unless otherwise specified.**

**We have a suite of tests that should be run before submitting a pull request. They are located in src/androidTestKiwixjava/org.../tests/ and they can be run by right clicking and selecting run tests** They can also be run using Android Gradle's `connectedAndroidTest`. As this runs the tests for all the build variants you may prefer to run just those for the debug build variant `./gradlew connectedKiwixDebugAndroidTest` 

Once you have your feature/fix ready on your fork submit a pull request and post the link in the GCI interface marking the task for review.

If you want realtime help outside of the GCI site feel free to ask on http://chat.kiwix.org/ or http://kiwixoffline.slack.com/ and we will try to answer as quickly as possible.

Have fun and enjoy the learning experience!

![A detailed view of a Kiwix page - ZMcCune (WMF) - CC BY-SA 4.0](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Kiwix_page_view.jpg/1280px-Kiwix_page_view.jpg)