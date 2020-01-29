# Android

1) In file `capacitor.config.json` be set value for `appId` to `com.upon.app`.

2) `ionic build --prod` - this builds the app to `webDir` directory specified in `capacitor.config.json`, 'dist'
in our case.

3) `npx cap copy` - copies the build output in #2 to `android` and `ios` directories.

4) `npx cap open android` - opens the app in Android Studio

5) Under Android Studio Build menu, select `Generate Signed Bundle/APK..` The app needs to be signed with the original Keystore and authorized with passwords for both the Keystore and the Key passwords. The app version will need to be incremented in `AndroidManifest.xml` file under `app/src` otherwise Google Play Console will reject it on upload.

6) In Google Play Console:
* a) select the U-pon app
* b) select Release Management -> App Releases
* c) tap MANAGE button on Production card
* d) tap CREATE NEW RELEASE
* e) and proceed with instructions here


# iOS

1) In file `capacitor.config.json` be set value for `appId` to `com.upon-ios.app`. We uploaded to Play Store first and the later found out that bundle identifier `com.upon.app` already exists on App Store.

2) `ionic build --prod` - this builds the app to `webDir` directory specified in `capacitor.config.json`, 'dist'
in our case.

3) `npx cap copy` - copies the build output in #2 to `android` and `ios` directories.

4) `npx cap open ios` - opens the app in Xcode

5) Verify the app version # under General tab and that the app is signed under Signing & Capabilities tab.

6) Run and verify the app on a connected iOS device

7) In Xcode menu select Product -> Archive and follow the steps in the Archive window to upload the app to AppStore Connect.

8) Once the app has been successfully uploaded proceed to AppStore Connect and select the U-pon app.

9) Under Activity tab you will see the recent upload.

10) Under select `+ Version or Platform` and follow instructions to release this version.