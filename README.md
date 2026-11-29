# Grassroots Mobile App

## Notes
The mobile app displays and submits the observations in field trials. 
It is written in Flutter and will available for both Android and iOS. 
The current version is a prototype and is only available for Android.

The full documentation is available at:

- [Grassroots Mobile App](https://grassroots.tools/documentation/mobile_app)


## Photo upload API key

The server only accepts photo uploads and plot limit updates from apps that send one of
the keys in its `PHOTO_RECEIVER_API_KEYS` setting. Give the app its key when building:

```
flutter build apk --dart-define=PHOTO_RECEIVER_API_KEY=<key>
flutter build ios --dart-define=PHOTO_RECEIVER_API_KEY=<key>
flutter run --dart-define=PHOTO_RECEIVER_API_KEY=<key>
```

or, for local development, add `"photo_receiver_api_key": "<key>"` to
`assets/cfg/custom_config.json` (git-ignored). Never put the key in `config.json` or commit
it. Without a key the app still reads photos and limits, but uploads and limit updates fail
with "this version of the app has no photo upload key".
