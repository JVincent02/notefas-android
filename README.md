# NoteFAS for Android

NoteFAS is a Java Android app for taking notes, studying with flashcards, setting reminders, and sharing notes. It was developed as a student project. The source includes sign-in and uses Firebase for account and data features.

## Code guide

- `app/src/main/java/com/example/projectnotes/Fragment/` contains the notes, cards, and reminders screens.
- `LoginActivity.java` handles sign-in. `MainActivity.java` coordinates navigation and shared notes.
- `Model/` and `Adapter/` contain data objects and screen adapters.

## Local setup

Open the project in Android Studio using its checked-in Gradle wrapper. Create your own Firebase Android app using the package ID in `app/build.gradle`, enable the sign-in providers you plan to use, and place its `google-services.json` in `app/`. Configure Firebase Realtime Database and Storage access for your test users. For Google sign-in, register your debug certificate with Firebase. Build a debug APK with `gradlew.bat assembleDebug` on Windows or `./gradlew assembleDebug` on macOS and Linux.

The original app targets Android SDK 31. Its legacy build and a live Firebase setup have yet to be reverified.
