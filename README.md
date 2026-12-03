<img src="docs/icon.png" width="128" alt="Shipyard app icon: a folded-paper boat at sunset">

# Shipyard

[![Latest release](https://img.shields.io/github/v/release/Rohitha97/shipyard)](../../releases/latest)
![macOS 14 or later](https://img.shields.io/badge/macOS-14%2B-blue)
[![MIT license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A Mac menu-bar app that watches a Git branch of your mobile app project and, every time something is merged, builds the app and installs it on every phone, tablet and simulator connected to your Mac — over USB or Wi-Fi.

Merge a pull request, pick up your phone, and the new build is already there. Works with Flutter, React Native, native iOS (Swift) and native Android (Kotlin) projects, and anything else you can build from a command line.

[![Shipyard demo video: the device list, branch picker, build history, build log and settings, shown with sample data](docs/demo-poster.jpg)](docs/demo.mp4)

**[▶ Watch the 40-second demo](docs/demo.mp4)** (with sound; sample data only)

![Shipyard's main window: Start, Stop and Build buttons beside the latest commit, and a list of devices showing each one's connection, installed commit and whether it has the latest build](docs/devices.jpg)

## What it does

- **Watches a branch.** Checks `origin/<branch>` every 60 seconds (configurable). A new commit starts a build.
- **You stay in control.** Start, Stop and Build buttons; switching branch waits for you instead of building.
- **Builds once, installs everywhere.** One build per platform per commit, pushed to every connected device.
- **Physical devices and simulators.** iPhones and iPads, Android phones, iOS simulators and Android emulators. Each row shows whether the device is on USB, Wi-Fi or is a simulator.
- **A queue for devices that aren't ready.** A locked or offline device gets the build as soon as it is unlocked or reconnects.
- **Per-device control.** An Auto switch per device, and an Install button for the ones you update by hand.
- **Status at a glance.** Latest, Update available, Locked, Failed or Not installed on every device, plus an "N of M on latest" count.
- **Build history with rollback.** The last five builds are kept, so you can put an older one back on a device.
- **Several projects.** Switch project and branch from the toolbar. Each project has its own devices and settings.
- **Remote testers.** Optionally upload every build to Firebase App Distribution for devices that are not on your network.
- **Notifications** when devices are updated or a build fails.
- **Leaves your checkout alone.** Builds happen in a separate Git worktree under `~/.shipyard/`.

![Build history: each kept build can be installed again on any connected device](docs/history.jpg)

## Requirements

- macOS 14 or later
- Xcode, for iOS devices and simulators
- Android SDK platform tools (`adb`), for Android devices
- Whatever your project builds with (Flutter, Node and CocoaPods, Gradle…) on your `PATH`
- A project whose Git remote is named `origin`

## Install

1. Download `Shipyard.zip` from the [latest release](../../releases/latest) and unzip it.
2. Move `Shipyard.app` to your Applications folder.
3. The app is not notarized by Apple, so macOS blocks the first launch. Either right-click the app and choose **Open**, or run:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Shipyard.app
   ```

## Getting started

1. Open Shipyard and choose your project folder. Shipyard works out what kind of project it is and fills in the build commands.
2. Pick the branch to follow in the toolbar (default `main`).
3. Connect your devices. They appear in the list within a minute; the refresh button checks immediately.

Each device needs a one-time setup before it can receive builds:

| Device | One-time setup |
|---|---|
| iPhone / iPad | Connect by USB once and trust the Mac, turn on Developer Mode, and register the device with your Apple developer team. For Wi-Fi, tick "Connect via network" in Xcode's Devices window. |
| Android | Turn on USB debugging, or Wireless debugging (Android 11+) and pair once with `adb pair`. |
| Simulator / emulator | Just start it. Simulators have Auto off by default so a merge doesn't replace an app you are debugging. |

## Controls

Three buttons sit next to the latest commit:

| Button | What it does |
|---|---|
| **Start** | Builds and installs new commits automatically, on devices with Auto on. |
| **Stop** | Stops whatever is running and stops automatic builds until you press Start. Shipyard keeps checking for commits and devices. |
| **Build** | Builds the latest commit now, without installing it. |

![The branch picker: a search field above a short list of branches, with the current one ticked](docs/branch-picker.jpg)

Pick the branch from the toolbar; the list is searchable. Changing the branch never starts a build. Shipyard shows the new branch's latest commit and waits, with Start highlighted, until you press Start or Build. To install on one device, use its Install button.

## Project types

When you add a folder, Shipyard looks at what is in it and picks starting build commands. You can change the type, or edit any command, in Settings.

| Type | Detected by | iOS | Android |
|---|---|---|---|
| Flutter | `pubspec.yaml` | `flutter build ios` | `flutter build apk` |
| React Native | `react-native` in `package.json` | `xcodebuild` on `ios/*.xcworkspace` | `./gradlew assembleRelease` in `android/` |
| iOS (Xcode) | an `.xcodeproj` or `.xcworkspace` | `xcodebuild` | not built |
| Android (Gradle) | `settings.gradle` or `build.gradle` | not built | `./gradlew assembleDebug` |
| Custom | anything else | you fill in | you fill in |

Things the starting commands assume, which you may need to adjust:

- **Xcode scheme:** named after the `.xcodeproj`. If yours differs, change `-scheme` in the command.
- **Android module:** named `app`. Kotlin Multiplatform projects usually use another module, such as `composeApp`.
- **Native Android builds the debug variant**, because a release APK only installs once the project has a signing config.
- **Expo projects** need their `ios/` and `android/` folders in the repository, or `npx expo prebuild` added to "Before building".

Flutter projects are the most tested. The other types use standard commands but have had far less real-world use, so expect to adjust a command or two.

## Settings

Open Settings with the gear button. These apply to the selected project:

| Setting | What it is for |
|---|---|
| Extra files to copy | Git-ignored files the build needs (fonts, local config), separated by spaces. They are copied from your project folder into the build copy. |
| Project type | Fills in the usual build commands for that kind of project. |
| Before building | Runs once per commit before any build, to fetch dependencies (`flutter pub get`, `npm install && (cd ios && pod install)`). |
| Build and output, per platform | The command that builds each platform and where the resulting `.app` or `.apk` ends up. Leave a build empty to skip that platform. Add your own flags here, for example `--dart-define-from-file=config/local.json`. |
| Apple team ID | Only needed when the Xcode project has no development team set. |
| Remote testers | Firebase app IDs and tester groups. See below. |

## Remote testers (optional)

Direct installs only reach devices on the same network as your Mac. For anyone elsewhere, Shipyard can upload each new build to [Firebase App Distribution](https://firebase.google.com/docs/app-distribution):

1. Install the Firebase CLI (`brew install firebase-cli`) and run `firebase login`.
2. In the Firebase console, open App Distribution for your project and create a tester group.
3. In Shipyard's Settings, fill in the Firebase app ID and the group name.

Every new build is then uploaded and the group is notified. iOS uploads use the development-signed build, so they install only on devices registered in your Apple developer account.

## Good to know

- Flutter builds are release builds for physical devices, because iOS debug builds will not launch from the home screen. Flutter simulators get a debug build.
- Installs use `devicectl`, `simctl` and `adb install -r`, which keep the app's data on the device.
- Rolling a device back to an older build turns its Auto switch off, so the next check does not undo it.
- Kept builds live in `~/.shipyard/<project>/builds/` and can take a few hundred MB each.
- Commands run with the environment of your login shell, including what `~/.zshrc` sets up, and are stopped if they run longer than an hour.
- Removing a project from Shipyard deletes its build copy and kept builds, never your project folder.
- Devices are found with Xcode's tools and `adb`, so the list is the same whatever the project is built with.
- If `adb` stops noticing a Wi-Fi phone that is still announcing itself on the network, Shipyard restarts the adb server (at most every five minutes, at most twice until the phone is seen again, and only when adb lists no devices). This briefly drops other adb sessions on the Mac.
- A phone connected by USB and Wi-Fi at the same time shows up as two devices.
- iOS apps can only be built on a Mac, and Shipyard itself is Mac-only.

## Security

- **Shipyard runs your project's build on your Mac.** Anyone who can push to the branch you watch can run code there, through build scripts, Gradle, CocoaPods or npm install hooks. Only watch branches whose contributors you trust.
- **Remote uploads follow the selected branch.** With Firebase configured, builds of whichever branch is selected go to your testers.
- **The release is not notarized by Apple**, so macOS cannot vouch for the download. If that matters to you, build from source.

## Build from source

```bash
git clone https://github.com/Rohitha97/shipyard.git
cd shipyard
./build-app.sh
open Shipyard.app
```

This needs Xcode's command-line tools. `./build-app.sh` also runs a small self-check.

To look around without a project or devices, start it with sample data:

```bash
open Shipyard.app --args --demo
```

## Command-line version

`shipyard.sh` is the original single-file script: it watches one branch and installs on every connected physical device, with no UI.

```bash
./shipyard.sh /path/to/flutter/project [branch]
```

Don't run it while the app is open on the same project; they share a build folder.

## Updating

Shipyard does not update itself. To update, download the [latest release](../../releases/latest) and replace the app in your Applications folder. Your projects, devices and kept builds are stored outside the app, so they stay as they are.

## Uninstall

1. Quit Shipyard and move `Shipyard.app` to the Trash.
2. To remove kept builds and build copies, delete the `~/.shipyard` folder.
3. To remove saved settings, run `defaults delete local.shipyard`.

Your own project folders are never touched.

## Feedback and contributing

Found a bug or want a feature? [Open an issue](../../issues). It helps to include your macOS version, the project type and the relevant lines from the build log.

Pull requests are welcome. Before opening one, run `./build-app.sh` and check that it prints `selftest ok`. The app is plain Swift and SwiftUI with no dependencies; please keep it that way.

## License

[MIT](LICENSE). Free to use, change and share.
