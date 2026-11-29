<img src="app/src/main/res/drawable/ic_prettiembee_logo.png" alt="PrettieMBee" width="72" />

# PrettieMBee

**English** | [Tiếng Việt](README.vi.md)

[![Build Release APK](https://github.com/PrettieMBee/PrettieMBee/actions/workflows/release.yml/badge.svg)](https://github.com/PrettieMBee/PrettieMBee/actions/workflows/release.yml)
[![Build APK](https://github.com/PrettieMBee/PrettieMBee/actions/workflows/build.yml/badge.svg)](https://github.com/PrettieMBee/PrettieMBee/actions/workflows/build.yml)

A root-required Android utility for injecting custom themes into MB Bank (`com.mbmobile`).

## Download

- **Official Release (signed APK):** [Releases (`release`)](https://github.com/PrettieMBee/PrettieMBee/releases/tag/release)
- **Canary Builds (debug APK from `main`):** [Releases (`canary`)](https://github.com/PrettieMBee/PrettieMBee/releases/tag/canary) or download artifacts from [GitHub Actions](https://github.com/PrettieMBee/PrettieMBee/actions).

## Features

- Inject themes into any pre-downloaded theme slot on the device or pick from the MB Store catalog, without being locked to a single hardcoded UUID.
- Download community themes from GitHub (automatically falling back to the `v1.0.0-themes` release if the `theme` branch is unavailable) or import a `.zip` theme archive directly from device storage.
- Automatically detect MB Bank's `UID:GID` and restore file ownership and SELinux context (`chown`, `chmod`, `restorecon`) on the `app_flutter` directory.
- Support Priority variants (`theme/token_priority.json`) when included in the theme and enabled by the user.
- Quickly open the theme details page inside MB Bank via the `mbbank://installingnew` deeplink after injection.

## Requirements

- Android 8.0 (API 26) or higher
- Rooted device using Magisk, KernelSU, or APatch
- MB Bank (`com.mbmobile`) installed and opened at least once

## Documentation

- [Custom Theme Creation Guide](docs/custom-theme.md)

## Building from Source

Requires JDK 17 and Android SDK (`compileSdk 34`):

```bash
git clone https://github.com/PrettieMBee/PrettieMBee.git
cd PrettieMBee
chmod +x gradlew
./gradlew assembleDebug
```

The debug APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.
- [`.github/workflows/release.yml`](.github/workflows/release.yml) builds the signed release APK and updates the rolling `release` GitHub Release.
- [`.github/workflows/build.yml`](.github/workflows/build.yml) builds debug APKs on pushes/PRs and updates the rolling `canary` pre-release from `main`.

## Disclaimer

PrettieMBee only replaces images and color configuration files inside MB Bank's `app_flutter/app_theme` directory. It does not modify the application's source code, `.dex` files, or authentication mechanisms. This project is intended for non-commercial UI personalization; users assume all responsibility when using it on their own devices.

## Credits

- **Repository Owner & App Developer:** anhiutangerine ([premierere](https://github.com/premierere))
- **Original Theme Repository & Community:** [cuynu](https://cuynutt.ddns.net/mbcp/tweaked-mbflutter-themes) and contributors inside and outside MBCP
- **Theme Contributors:** cuynu, TsumugiShiina0, nguyencaoantuong, khoictm, Fukiame, minhwuangbeo, Meowice

## License

Released under the [GPL-3.0](LICENSE) license.
