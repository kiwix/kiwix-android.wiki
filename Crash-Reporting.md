**Kiwix Android** (custom) app(s) use a **custom crash reporter**. On a crash we prompt the user to send an email to us containing details of the crash.

Here is how it looks like:


Crash reporting is only enabled when Kiwix Android is built with the `release` buildType. This means that users can only benefit of it with official published releases, not with nightlies or local development builds (with `debug` buildType).

We do not collect any information without the consent of the user.

The functionality can be seen in [this file](https://github.com/kiwix/kiwix-android/blob/master/app/src/main/java/org/kiwix/kiwixmobile/error/ErrorActivity.java).