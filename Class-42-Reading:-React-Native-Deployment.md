# React Native Deployment

## [React Native Deployment](https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7)

## Over-the-Air (OTA)

An OTA update does pretty much what it says. You send an update out, the user downloads it, and the app updates — much like the web. Typically this happens behind the scenes. OTA updates are a strong point of React Native (and other technologies like Cordova). Since we, the developers, usually write our logic in JavaScript (which doesn’t have to be compiled and installed) we can just send out a new JavaScript bundle, and once the user downloads it they have the updated logic! No waiting required.

## App Store

If you don’t want to send an update OTA or you’ve made a change that requires it (more on that later), you can update via the app store. Doing so means you use the regular tools (either iTunes Connect or Google Play Developer Console) to upload a new .ipa or .apk.

## [React Native Log](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed)

## [React Native Platform Specific Code](https://facebook.github.io/react-native/docs/platform-specific-code)

## [Apple Developers](https://developer.apple.com/)

## [Google Developers for Android users](https://play.google.com/apps/publish/signup/)