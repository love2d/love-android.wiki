# Building LÖVE for Android - Android Studio

This guide will show you how to build LÖVE for Android using Android Studio. Android Studio is supported on Windows, Mac, and Linux.

## Install and Configure Android Studio
If you haven't already, install Android Studio from [here](https://developer.android.com/studio/index.html).

Open up the SDK Manager (under configure) and check (if not already checked) the following:

Under SDK Platforms:

* Android 9.0 (Pie) [API 28]

Under SDK Tools:

* Android SDK Platform-Tools
* Android SDK Tools
* Support Repository -> Android Support Repository
* NDK

If you're building for LÖVE 0.10.2, you have to use NDK r14b as their build scripts haven't updated for latest NDK. If you're building for LÖVE 11.3, that limitation no longer applies.

Go ahead and apply, and it will take some time to download these packages.

## Import love-android
If you haven't downloaded love-android, do it now. Either you can download the repository as a .zip file from [here](https://github.com/love2d/love-android/archive/master.zip) and extract it, or use git to clone this project (see **Important** notices at the readme in this case).

Next, import the project using the "Import Project (Gradle, Eclipse, ADT, etc.)" from the "Welcome to Android Studio" window.

If you get a sync error saying "Could not find com.android.tools.build:gradle:3.0.1.", go ahead and add the Google Maven Repository and re-sync the project.

## Game Packaging and Building
Package the game using according to [Game Packaging](https://bitbucket.org/MartinFelis/love-android-sdl2/wiki/edit/Game%20Packaging).

**Instead of deploying with Ant, just build the project under `Build -> Make Project`.**

The output apk will be `app/build/outputs/apk/debug/app-debug.apk`.