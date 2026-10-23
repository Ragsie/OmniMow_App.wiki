# Building from source

## Branches and builds

The app's development happens in `Ragsie/app_test`. According to its `CHANGELOG.md`:

| Repository / branch | App name | Application ID | Use |
|---------------------|----------|----------------|-----|
| `Ragsie/app_test`, branch **`realease`** | **OmniMow** | `com.omnimow.app` | The release build, with the newest fixes (live video, notifications, reconnect) |
| `Ragsie/app_test`, branch `main` | `omnimow-test` | `com.omnimow.test` | Test build; can be installed next to the release build |
| `Ragsie/app_test`, branch `dev` | `omnimow-test` | `com.omnimow.test` | Development: [mower software updates](Mower-Software-Updates) from the app. Build it by hand (**Run workflow**, branch `dev`) or merge it into `main` |
| `Ragsie/OmniMow_App` | OmniMow | `com.omnimow.app` | The public repository the in-app updater checks |

The workflow (`.github/workflows/main.yml`) runs on pushes to **`main`**, on **`v*` tags** and **by hand**.
A push to `realease` does not start a build: start it by hand under **Actions → OmniMow Android & iOS
Build → Run workflow**, branch `realease`, or push a `v*` tag from that branch.

## Requirements

* [Flutter](https://docs.flutter.dev/get-started/install) **stable** channel, with a Dart SDK that
  satisfies `sdk: ^3.13.1` in `pubspec.yaml`
* **Android:** Android Studio or the Android SDK, and Java 17
* **iOS:** a Mac with Xcode (and CocoaPods)

```bash
git clone https://github.com/Ragsie/OmniMow_App.git
cd OmniMow_App
flutter pub get
flutter doctor           # check the toolchain
```

## Run on a device

```bash
flutter devices          # list connected phones and emulators
flutter run              # debug build with hot reload
```

An Android emulator usually cannot reach the mower on your home network through auto-discovery (it has
its own virtual network). Add the mower by hand with its IP address instead.

## Android release APK

```bash
flutter build apk --release --build-name=1.0.0 --build-number=42
# → build/app/outputs/flutter-apk/app-release.apk
```

### Signing

`android/app/build.gradle.kts` signs the release build with `android/app/release-key.jks` **if that file
exists**, with these environment variables:

| Variable | Default |
|----------|---------|
| `KEYSTORE_PASSWORD` | `mysecretpassword` |
| `KEY_ALIAS` | `omnimow` |
| `KEY_PASSWORD` | `mysecretpassword` |

Without the keystore, the release build is **debug-signed**. Create your own keystore:

```bash
keytool -genkey -v -keystore android/app/release-key.jks -keyalg RSA -keysize 2048 \
        -validity 10000 -alias omnimow
```

> Keep the keystore and its passwords safe, and never commit them. Android only installs an update over
> an existing app if both are signed with the same key.

The application ID is `com.omnimow.app`.

## iOS

```bash
flutter build ios --release --no-codesign
```

To sideload the result, package `build/ios/iphoneos/Runner.app` in a `Payload/` folder and zip it (see
[Installing the app](Installing-the-App#ios)). With an Apple developer account you can instead open
`ios/Runner.xcworkspace` in Xcode, choose your team under *Signing & Capabilities* and run it on your
iPhone.

## App icon

The icons are generated with `flutter_launcher_icons` from `assets/icon.png` (Android adaptive icon:
`assets/adaptive-foreground.png` on `#1B1F24`):

```bash
dart run flutter_launcher_icons
```

## CI/CD: the release pipeline

The workflow (`.github/workflows/build.yml` in `OmniMow_App`, `.github/workflows/main.yml` in `app_test`)
runs on every push to `main`, on tags `v*` and by hand (*workflow_dispatch*). It publishes its release in
the repository it runs in:

| Job | Runner | Does |
|-----|--------|------|
| **Build Android APK** | ubuntu-latest | Java 17 + Flutter stable → `flutter build apk --release` with the version from `pubspec.yaml` and the workflow run number as build number → uploads it to a GitHub release |
| **Build iOS Package** | macos-latest | `flutter build ios --release --no-codesign` → `Payload/Runner.app` zip → adds it to the same release |

| Trigger | Release tag | Files |
|---------|-------------|-------|
| Push to `main`, or a manual run | `latest` (rolling, replaced on every run) | `OmniMow-latest-android.apk`, `OmniMow-latest-ios-unsigned.zip` |
| Tag `v1.2.3` | `v1.2.3` | `OmniMow-v<version>-<build>.apk`, `OmniMow-v<version>-<build>-ios-unsigned.zip` |

### Repository secrets for a signed APK

| Secret | Contents |
|--------|----------|
| `KEYSTORE_BASE64` | The keystore, base64-encoded: `base64 -w0 android/app/release-key.jks` |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias |
| `KEY_PASSWORD` | Key password |

Without `KEYSTORE_BASE64`, CI builds a debug-signed APK.

### Publishing a stable version

1. Raise `version:` in `pubspec.yaml` (e.g. `1.1.0+1`; the build number after `+` is replaced by the
   workflow run number in CI).
2. Commit, then tag and push:
   ```bash
   git tag v1.1.0
   git push origin v1.1.0
   ```

The in-app updater compares the version first and then the build number, so a higher `version:` is
always seen as newer. See [Settings and app updates](Settings-and-App-Updates#app-updates).
