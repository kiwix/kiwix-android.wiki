# Crash Reporting
This app uses a custom crash reporter, on a crash we prompt the user to send an email to us containing details of the crash. The functionality can be seen in [this file](https://github.com/kiwix/kiwix-android/blob/master/app/src/main/java/org/kiwix/kiwixmobile/error/ErrorActivity.java).

Crash reporting is only enabled on the release buildType.

We do not collect any information without the consent of the user.