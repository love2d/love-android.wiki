Game Packaging
=====

This documentation entails game packaging:


* [How to package the apk with your own LÖVE game](#how-to-package-the-apk-with-your-own-lÖve-game)
* [How to give your package a unique name](#how-to-give-your-package-a-unique-name)
* [How to change the version](#how-to-change-the-version)
* [How to change the name](#how-to-change-the-name)
* [How to change the icon](#how-to-change-the-icon)
* [How to create Android Application Bundle](#how-to-create-android-application-bundle)

For set up instructions see:

* [[Building LÖVE for Android - Linux]]
* [[Building LÖVE for Android - Windows]]
* [[Building LÖVE for Android - Mac OS X]]

How to package the apk with your own LÖVE game
-----

Create a folder named assets in `app/src/main` of the root of the `love-android` repository and place your game in it; you can use the shell (Windows user should use `copy` instead of `cp`): 

```
cd app/src/main
mkdir assets
cp path/to/your/game/foo.love assets/game.love
```

**Note**: your game file **must** be called `game.love` for the application to find it.

Use **Gradle** to deploy: `gradlew assembleEmbed` (APK) or `gradlew bundleEmbed` (AAB)

You should now have an APK/AAB that should run on your device located at `app/build/outputs/(apk|bundle)/embed(Release)`.

How to give your package a unique name
-----

This will prevent the app from overwriting any apk that was installed with the same package name.

Change the package name in `app/build.gradle`

A `diff` might look like this for example:

```diff
diff --git a/app/build.gradle b/app/build.gradle
index 0fe2ee07..44fcdf9b 100644
--- a/app/build.gradle
+++ b/app/build.gradle
@@ -5,7 +5,7 @@ android {
     buildToolsVersion '30.0.2'
     ndkVersion '21.3.6528147'
     defaultConfig {
-        applicationId "org.love2d.android"
+        applicationId "com.josefnpat.loveburgers"
         versionCode 29
         versionName "11.3a"
         minSdkVersion 14
```

**Then re-deploy.**

How to change the version
-----

`love-android` defaults to it's current version of the love engine: `11.3`

Therefore I would suggest when deploying, append your game name and version to the end like this: `11.3-loveburgers-v0.1`  
Or if your project has its own semantic versioning (say version `0.1`): `0.1`

With this in mind, update the `app/build.gradle` section named `versionName`. This is what a `diff` might look like:

```diff
diff --git a/app/build.gradle b/app/build.gradle
index 0fe2ee07..1338f16f 100644
--- a/app/build.gradle
+++ b/app/build.gradle
@@ -6,8 +6,8 @@ android {
     ndkVersion '21.3.6528147'
     defaultConfig {
         applicationId "org.love2d.android"
-        versionCode 29
-        versionName "11.3a"
+        versionCode 1
+        versionName "0.1"
         minSdkVersion 14
         targetSdkVersion 30
     }
```

**Note**: For every version you released, including patch releases of your game, increment the `versionCode` by 1!

**Then re-deploy.**

How to change the name
-----

You will have to update `app/src/embed/AndroidManifest.xml`. For this, you will need two strings:

**A string that will show when:**

* You are installing it
* Are looking at the app info

e.g. `LoveBurgers 0.1`

This string can be found under application[android:label].

**A string that will show when:**

* You view it in the task manager.
* You are presented with an icon with the text under it.
* You view it in the applications manager.

e.g. `LoveBurgers`

This string can be found under application activity[android:label].

For both of these strings, this is what a diff could look like:

```diff
diff --git a/app/src/embed/AndroidManifest.xml b/app/src/embed/AndroidManifest.xml
index 263a4429..7fd39629 100644
--- a/app/src/embed/AndroidManifest.xml
+++ b/app/src/embed/AndroidManifest.xml
@@ -10,13 +10,13 @@
   <application
       android:allowBackup="true"
       android:icon="@drawable/love"
-      android:label="LÖVE for Android"
+      android:label="LoveBurgers 0.1"
       android:usesCleartextTraffic="true"
          tools:node="replace" >
       <activity
         android:name="org.love2d.android.GameActivity"
         android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|keyboard|keyboardHidden|navigation"
-        android:label="LÖVE for Android"
+        android:label="LoveBurgers"
         android:launchMode="singleTask"
         android:screenOrientation="landscape"
         android:resizeableActivity="false"
```

**Note**: It's normally unnecessary to modify activity[android:name] unless you have special needs.

**Then re-deploy.**

How to change the icon
-----

Simply replace the following images in the `res` folder with PNG's of the same size:

* `drawable-hdpi/love.png` (72x72)
* `drawable-mdpi/love.png` (42x42)
* `drawable-xhdpi/love.png` (96x96)
* `drawable-xxhdpi/love.png` (144x144)

Here is an example set:

![drawable-xxhdpi](http://i.imgur.com/pqblTm7.png) 
![drawable-xhdpi](http://i.imgur.com/V65m2mt.png)
![drawable-hdpi](http://i.imgur.com/6ck82OD.png)
![drawable-mdpi](http://i.imgur.com/YSVeX5r.png)

**Then re-deploy.**

How to create Android Application Bundle
-----

Instead of running `gradlew assembleEmbedRelease`, run `gradlew bundleEmbedRelease`.
