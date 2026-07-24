# Contact App (Flutter)

A small Flutter contact-management application backed by Cloud Firestore. It lists contacts in real time, lets a user search locally by name, and provides screens to add, edit, and delete contact records.

## Legacy compatibility

This is a legacy Flutter project. It must be used with a compatible legacy Flutter/Dart toolchain; it must **not** be assumed to build, test, or run on current Flutter releases.

The repository declares a Dart SDK constraint of `>=2.1.0 <3.0.0`, and its code uses APIs that have since changed or been removed. Choose a Flutter SDK from the Dart 2.x era that resolves the dependencies below, then verify it locally with `flutter pub get` and `flutter test`. Modernizing the app is a separate effort and is not covered by this repository's setup instructions.

## Verified project versions

These versions are taken from the files tracked in this repository:

| Component | Version / configuration |
| --- | --- |
| Dart SDK constraint | `>=2.1.0 <3.0.0` |
| `cloud_firestore` | `^0.9.5+2` |
| `validate` | `^1.7.0` |
| `cupertino_icons` | `^0.1.2` |
| Android Gradle Plugin | `3.2.1` |
| Google Services Gradle plugin | `4.0.1` |
| Gradle wrapper | `4.10.2` |
| Android compile / target SDK | 28 / 28 |
| Android minimum SDK | 16 |

The Android build still references `jcenter()` and legacy Android support libraries. These are compatibility constraints, not recommendations for a new application.

## Architecture

The application is intentionally small and has no state-management framework:

```text
lib/main.dart
  └── ui/listview_contato.dart     Contact list, search, navigation, deletion UI
        └── ui/contato_screen.dart Create/edit form and validation
              └── service/firebase_firestore_service.dart
                    └── Cloud Firestore collection: contatos
lib/model/contato.dart             Contact model and Firestore map conversion
```

`FirebaseFirestoreService` is a singleton wrapper around the legacy `Firestore.instance` API. The list screen subscribes to collection snapshots and sorts the received contacts in memory.

## Firestore CRUD

Documents are stored in the `contatos` collection. Each document uses these fields:

| Field | Description |
| --- | --- |
| `id` | Firestore document ID |
| `nome` | Contact name |
| `telefone` | Phone number |
| `endereco` | Address |
| `email` | Email address |

The service creates, updates, and deletes documents in Firestore transactions. Reads use a live snapshots stream. Access must be granted by Firestore security rules appropriate for the environment; this repository does not include Firestore rules.

## Firebase configuration

`android/app/google-services.json` is intentionally ignored and is not tracked. Obtain the Android configuration file for your own Firebase project from the Firebase console, ensure its Android app registration matches this app's application ID, and save the downloaded file at:

```text
android/app/google-services.json
```

`android/app/google-services.json.example` documents the expected JSON shape using placeholders only. It is not a usable Firebase configuration and should not be copied as credentials.

A real configuration file was previously public in Git. Treat any credentials or identifiers it contained as exposed: review API-key restrictions and Firebase project access, rotate or restrict keys where appropriate, and consider Git-history cleanup if the exposure policy requires it. Removing the file from the current branch does not remove it from existing Git history, forks, clones, caches, or releases.

## Setup

1. Install a legacy Flutter SDK compatible with the constraints above and make `flutter` available on `PATH`.
2. Create or select a Firebase project and register the Android application using the package ID configured in `android/app/build.gradle`.
3. Download that project's `google-services.json` and place it at `android/app/google-services.json`. Do not commit it.
4. Configure Firestore and security rules for the intended environment.
5. Fetch dependencies:

   ```bash
   flutter pub get
   ```

If dependency resolution fails, the installed Flutter/Dart SDK is likely too new for this project. Use a compatible legacy SDK rather than assuming the application supports the current Flutter release.

## Run

Connect an Android device or start an emulator, then run:

```bash
flutter run
```

The Android Google Services plugin is applied by the project, so the real Firebase configuration file must be present before an Android build can succeed.

## Tests

Run the tracked widget tests with:

```bash
flutter test
```

The included test is the default counter-app smoke test and does not describe the contact UI or Firebase behavior. It is expected to require replacement before it can be treated as meaningful regression coverage. There are no tracked unit, Firestore emulator, integration, or end-to-end tests.

## Build

With a compatible legacy toolchain and a real local Firebase configuration:

```bash
flutter build apk
```

The checked-in Android release build uses debug signing. Configure a dedicated release signing configuration before distributing an APK or App Bundle.

## Integration and deployment

No CI/CD workflow, Fastlane configuration, or deployment pipeline is tracked in this repository. A production pipeline should supply `google-services.json` through secret-managed build inputs, use a protected release signing key, execute tests, and publish only from reviewed release artifacts. It should also enforce the Firebase API-key and Firestore-rule restrictions required by the target environment.

## Production limitations

- The dependency and Android build stacks are obsolete and may no longer be supported by their upstream services.
- Firestore rules, authentication, observability, backups, and data-retention policies are not versioned here.
- Error handling mainly prints errors and may silently return `null` or `false`.
- Contact search and sorting occur in memory, which does not scale well for large collections.
- The repository does not include release signing or automated deployment.

## AI-assisted changes

AI tools may be used to help draft code or documentation, but their output must be reviewed, tested with the compatible legacy toolchain, and checked for secrets before it is committed. Do not provide Firebase credentials, production data, signing keys, or other sensitive material to AI tools.
