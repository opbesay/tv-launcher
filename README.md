# Simple Launcher for Android TV (Android 7.0+)

## Build
Android Studio: Open this folder, then Build > Build APK(s).
Or push the folder to a GitHub repository and download the APK from the Actions tab.

## Install
Turn on Developer options and network debugging on the TV, then:

    adb connect TV_IP_ADDRESS
    adb install app-debug.apk

## Make it the home screen
Press Home and pick Simple Launcher if the TV asks. Many TVs don't ask.
Then you can disable the stock launcher, AFTER checking this one opens and works:

    Google TV:  adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
    Android TV: adb shell pm disable-user --user 0 com.google.android.tvlauncher

To undo, use the same package name:

    adb shell pm enable PACKAGE_NAME
