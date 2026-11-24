# Building from source

## Builds

The workflow (`.github/workflows/main.yml`) runs on pushes to **`main`**, on **`v*` tags** and **by hand**
(**Actions → OmniMow Android & iOS Build → Run workflow**, any branch). In a **private** repository
(e.g. a private fork) pushes to `main` build nothing: start the build by hand or with a `v*` tag, so it
uses no Actions minutes by itself (the iOS job runs on macOS, which counts ten times).

It publishes each build as a release in **the repository it runs in**, and the app looks for updates in
**that repository's** releases: the official builds update from `Ragsie/OmniMow_App`, the builds of a
fork from the fork (see [CI/CD](#cicd-the-release-pipeline)).

Every build is the app **OmniMow** with the application ID `com.omnimow.app`, so a build from another
repository replaces the installed app (see
[Settings and app updates](Settings-and-App-Updates#builds-from-another-repository)).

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

The app looks for updates in the releases of `Ragsie/OmniMow_App`. Add
`--dart-define=UPDATE_REPO=<owner>/<repo>` to the build command to use another repository.

### Signing

`android/app/build.gradle.kts` signs the release build with `android/app/release-key.jks` **if that file
exists**, with these environment variables:

| Variable | Default |
|----------|---------|
| `KEYSTORE_PASSWORD` | none, required |
| `KEY_ALIAS` | `omnimow` |
| `KEY_PASSWORD` | none, required (the same as `KEYSTORE_PASSWORD` for a PKCS12 keystore) |

Gradle reads the passwords as soon as it loads the build file, for every build. So while
`release-key.jks` is in `android/app/`, **every** Android build needs them, also debug builds and
`flutter run`. Without them it stops with `KEYSTORE_PASSWORD is not set` (or `KEY_PASSWORD is not set`).
Only put the keystore there when you sign a build. Without the keystore, a local release build is
**debug-signed** (CI does not build without it, see [below](#repository-secrets-for-a-signed-apk)).

Create your own keystore once, outside the repository:

```bash
keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 \
        -validity 10000 -alias omnimow
```

> Pick a long, random password, keep the keystore and the password in a password manager, and
> never commit them. Android only installs an update over
> an existing app if both are signed with the same key.

To sign a release build, copy the keystore in, type the password, build, and take the keystore out
again:

```bash
cp /path/to/release-key.jks android/app/
read -rsp "Keystore password: " KEYSTORE_PASSWORD; echo
export KEYSTORE_PASSWORD KEY_PASSWORD="$KEYSTORE_PASSWORD"
flutter build apk --release --build-name=1.0.0 --build-number=42
rm android/app/release-key.jks
unset KEYSTORE_PASSWORD KEY_PASSWORD
(cd android && ./gradlew --stop)
```

You type the password at a prompt and not in a command, so it stays out of your shell history, and
`-s` hides it while you type. The last two lines forget it again: the shell keeps exported variables,
and the Gradle daemon keeps the environment it was started with. In zsh (the default shell on macOS) the `read` line is
`read -rs 'KEYSTORE_PASSWORD?Keystore password: '; echo`.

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

The workflow (`.github/workflows/main.yml`) runs on every push to `main` (in a private repository only
by hand), on tags `v*` and by hand (*workflow_dispatch*). It publishes its release in the repository it runs in:

| Job | Runner | Does |
|-----|--------|------|
| **Build Android APK** | ubuntu-latest | Java 17 + Flutter stable → `flutter build apk --release` with the version from `pubspec.yaml` and the workflow run number as build number → uploads it to a GitHub release |
| **Build iOS Package** | macos-latest | `flutter build ios --release --no-codesign` → `Payload/Runner.app` zip → adds it to the same release |

| Trigger | Release tag | Files |
|---------|-------------|-------|
| Push to `main`, or a manual run | `v<version>-<run number>`, e.g. `v1.0.0-8`: a new release per build, older ones stay | `OmniMow-v<version>-<build>.apk`, `OmniMow-v<version>-<build>-ios-unsigned.zip` |
| Tag `v1.2.3` | `v1.2.3` | `OmniMow-v<version>-<build>.apk`, `OmniMow-v<version>-<build>-ios-unsigned.zip` |

The actions in the workflow file are pinned to a commit SHA, with the version in a comment:
`uses: actions/checkout@<sha> # v4.4.0`. To update one, look up the commit of the new tag with
`git ls-remote https://github.com/<owner>/<action> <tag> '<tag>^{}'` (the last line is the commit) and
change both the SHA and the comment. `subosito/flutter-action` calls `actions/cache` by tag itself, so the
Android job, which has the keystore, runs without the Flutter cache.

### Repository secrets for a signed APK

| Secret | Contents |
|--------|----------|
| `KEYSTORE_BASE64` | The keystore, base64-encoded |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias, e.g. `omnimow` (the default in `build.gradle.kts` only applies to local builds) |
| `KEY_PASSWORD` | Key password |

Set them with the [GitHub CLI](https://cli.github.com/), in the folder with your keystore:

```bash
base64 -w0 release-key.jks | gh secret set KEYSTORE_BASE64 --repo <owner>/<repo>
gh secret set KEYSTORE_PASSWORD --repo <owner>/<repo>
gh secret set KEY_PASSWORD --repo <owner>/<repo>
gh secret set KEY_ALIAS --repo <owner>/<repo> --body omnimow
```

On macOS the first line starts with `base64 -i release-key.jks`. The base64 goes straight into `gh`
instead of onto the screen, and without a value `gh secret set` asks for it, so the passwords stay out
of your shell history. You can also add the secrets under **Settings → Secrets and variables → Actions**.

Every build must be signed with **the same key**: Android only installs an update signed with the key of
the installed app, and otherwise refuses it with "App not installed". So CI stops:

* when one of the four secrets is missing (the error names it), and
* when the APK's signing certificate is not the one in `android/app/signing-cert.sha256` (the SHA-256
  of the release certificate). The job summary shows the certificate every build was signed with.

A fork with its own keystore puts the SHA-256 of its certificate in that file (a failed build shows it).

### Update repository

Both jobs build with `--dart-define=UPDATE_REPO=${{ github.repository }}`, so the in-app updater checks
the releases of the repository the build ran in. A fork therefore needs no code change to get its own
updates.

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
