# projects – mobile and embedded projects

| Project | What it does | Stack |
| --- | --- | --- |
| [`bornesan`](./bornesan) | Mobile app with Firebase sign-up, sign-in and password reset, and separate home screens for visitors, admins and super-admins based on the user's role in Firestore | Flutter, Dart, Firebase Auth, Cloud Firestore |
| [`ARDUINO PROJECTS`](./ARDUINO%20PROJECTS) | Arduino sketches for digital output control | Arduino C++ |

## Run the Flutter app

```bash
cd bornesan
flutter pub get
flutter run
```

You need your own Firebase project. Replace `lib/firebase_options.dart` and the platform config files by running `flutterfire configure`.
