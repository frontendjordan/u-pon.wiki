# Android

1) In file `capacitor.config.json` be set value for `appId` to `com.upon.app`.

2) `ionic build --prod` (this builds the app to `webDir` directory specified in `capacitor.config.json`, 'dist'
in our case.

3) `npx cap copy` (copies the build output in #2 to `android` and `ios` directories.

4) `npx cap open android` - opens the app in Android Studio


# iOS

1) In file `capacitor.config.json` be set value for `appId` to `com.upon-ios.app`. We uploaded to Play Store first and the later found out that bundle identifier `com.upon.app` already exists on App Store.

2) `ionic build --prod` (this builds the app to `webDir` directory specified in `capacitor.config.json`, 'dist'
in our case.

3) `npx cap copy` (copies the build output in #2 to `android` and `ios` directories.

4) `npx cap open ios` - opens the app in Xcode