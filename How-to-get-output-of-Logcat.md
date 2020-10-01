Logcat is the logging system of Android. The following steps are required to obtain it:

1. [Enable Developer Options of your Android Device](#markdown-header-enable-developer-options-of-your-android-device)
2. Install the Android SDK
3. Connect your device via USB
4. Connect to your device using [ADB](https://developer.android.com/studio/command-line/adb): ```adb start-server```
4. Get the logcat ouptut using ```adb logcat```.

#### Enable Developer Options of your Android Device

Please refer to the [official Android Developer documentation on how to enable Developer Options](https://developer.android.com/studio/debug/dev-options#enable). Some devices may have slightly different location of the "Build Number", in that case, you can search for `<device name/rom name> usb debugging` in your favorite search engine.
