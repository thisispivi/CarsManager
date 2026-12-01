<div align="center">
  <img alt="Cars Manager banner" src="./logos/CarsManagerBanner.png" width="1983" height="793" style="max-width: 100%; height: auto;">
</div>

# [Cars Manager](https://carsmanager.pivi.dev/)

A local-first vehicle companion for tracking fuel, maintenance, insurance,
taxes, fines, repairs, deadlines, and ownership costs from one dashboard. It is
built with Flutter and Dart and runs on Android, iOS, the web, and desktop.

![Flutter](https://img.shields.io/badge/flutter-02569B.svg?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/dart-0175C2.svg?style=for-the-badge&logo=dart&logoColor=white) ![Riverpod](https://img.shields.io/badge/riverpod-40C4FF.svg?style=for-the-badge&logo=flutter&logoColor=white) ![GoRouter](https://img.shields.io/badge/go_router-111827.svg?style=for-the-badge&logo=flutter&logoColor=white) ![Android](https://img.shields.io/badge/android-3DDC84.svg?style=for-the-badge&logo=android&logoColor=white) ![iOS](https://img.shields.io/badge/ios-000000.svg?style=for-the-badge&logo=apple&logoColor=white) ![Web](https://img.shields.io/badge/web-4285F4.svg?style=for-the-badge&logo=googlechrome&logoColor=white) ![Husky](https://img.shields.io/badge/husky-42B983.svg?style=for-the-badge) ![commitlint](https://img.shields.io/badge/commitlint-000000.svg?style=for-the-badge&logo=commitlint&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github_actions-2088FF.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/github_pages-222222.svg?style=for-the-badge&logo=github&logoColor=white) ![AI-generated](https://img.shields.io/badge/ai--generated-FF69B4.svg?style=for-the-badge) ![Deprecated](https://img.shields.io/badge/deprecated-6E7681.svg?style=for-the-badge)

The [web app](https://carsmanager.pivi.dev/) runs in your browser and keeps its
data in local storage. Android APKs are attached to every
[GitHub release](https://github.com/thisispivi/CarsManager/releases).

> [!WARNING]
> Cars Manager is deprecated and will no longer be updated.

## Tech Stack

- **App**: Flutter (stable channel) and Dart.
- **State and navigation**: Riverpod 2 with code generation, and GoRouter.
- **Models**: Freezed and json_serializable.
- **Interface**: Material, fl_chart, flutter_animate, flutter_svg, the Inter
  font through google_fonts, and country_flags.
- **Storage**: a JSON file on device, or `localStorage` on the web.
- **Platform services**: flutter_local_notifications, share_plus, file_picker.
- **Delivery**: GitHub Actions builds the APKs and publishes the web app to
  GitHub Pages.
- **Quality**: flutter_lints, riverpod_lint, flutter test, Husky, and
  commitlint.

## Features

- **Vehicle dashboard** — active car hero, monthly summary, recent activity, quick actions, and upcoming deadlines.
- **Garage management** — add, edit, delete, and switch vehicles with image-led cards and status indicators.
- **Vehicle detail pages** — overview, fuel, expenses, and timeline tabs for each car.
- **Fuel tracking** — fuel entries, total spend, liters/kWh, average prices, and year-based charts.
- **Expense tracking** — insurance, inspection, tax, repair, and fine records with category-specific views.
- **Reminders** — local notifications for insurance, inspection, and tax due dates.
- **Analytics** — total cost overview, category breakdown, cost per car, monthly trend table, and CSV export.
- **Search** — global search across vehicles and tracked records.
- **Settings** — theme, language, units, currency, notification preferences, export, reset, and app info.
- **Internationalisation** — English and Italian UI through Flutter gen-l10n.
- **Responsive layout** — bottom navigation on mobile, navigation rail on tablet, sidebar on desktop.
- **Cross-platform** — Android, iOS, web, Windows, macOS, and Linux project targets.

## Screenshots

<table>
  <tr>
    <th>Dashboard</th>
    <th>Garage</th>
    <th>Analytics</th>
  </tr>
  <tr>
    <td><img alt="Cars Manager dashboard in light mode" src="docs/screenshots/android/light/01-dashboard.png" width="220"></td>
    <td><img alt="Cars Manager garage in light mode" src="docs/screenshots/android/light/02-garage.png" width="220"></td>
    <td><img alt="Cars Manager analytics in light mode" src="docs/screenshots/android/light/06-analytics.png" width="220"></td>
  </tr>
  <tr>
    <td><img alt="Cars Manager dashboard in dark mode" src="docs/screenshots/android/dark/01-dashboard.png" width="220"></td>
    <td><img alt="Cars Manager garage in dark mode" src="docs/screenshots/android/dark/02-garage.png" width="220"></td>
    <td><img alt="Cars Manager analytics in dark mode" src="docs/screenshots/android/dark/06-analytics.png" width="220"></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    Screens["Feature screens"] <--> Providers["Riverpod providers"]
    Router["GoRouter"] --> Screens
    Screens --> DesignSystem["Shared design system"]
    Providers --> Storage[("JSON file or localStorage")]
    Providers --> Notifications["Local notifications"]
```

1. GoRouter maps every tab to a feature screen, so web URLs deep-link.
2. Screens read and change state only through Riverpod providers.
3. Providers persist every car and record on the device. There is no backend
   and no account.

[ARCHITECTURE.md](./ARCHITECTURE.md) covers the layers in detail.

## Getting Started

```bash
git clone https://github.com/thisispivi/CarsManager.git
cd CarsManager
```

### Development

You need Flutter on the stable channel. Node.js 20 and npm 10 are only needed
for the repository tooling (commit linting and hooks).

```bash
npm install
cd cars_manager
flutter pub get
flutter run            # or: flutter run -d chrome
```

[ENVIRONMENT_SETUP.md](./ENVIRONMENT_SETUP.md) covers installing the SDKs.

### Commands

Run them from the repository root.

| Command                 | What it does                               |
| ----------------------- | ------------------------------------------ |
| `npm run verify`        | Format check, analysis, and tests          |
| `npm run analyze`       | `flutter analyze --fatal-infos`            |
| `npm test`              | `flutter test`                             |
| `npm run format`        | Formats the Dart code                      |
| `npm run generate`      | Runs build_runner for Freezed and Riverpod |
| `npm run build:android` | Release APKs split by architecture         |
| `npm run build:web`     | Release web build                          |

## Development checks

Husky runs lint-staged on commit and commitlint on the commit message. CI runs
the format check, analysis, and tests on every pull request.

## Deployment

### Android

```bash
cd cars_manager
flutter build apk --release --split-per-abi
```

| ABI        | APK                                                         |
| ---------- | ----------------------------------------------------------- |
| ARM 64-bit | `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk`   |
| ARM 32-bit | `build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk` |
| x86 64-bit | `build/app/outputs/flutter-apk/app-x86_64-release.apk`      |

`flutter build apk --release` builds one universal APK instead, at
`build/app/outputs/flutter-apk/app-release.apk`.

### Web

`flutter build web --release` writes the site to `cars_manager/build/web/`.
The Deploy workflow publishes it to GitHub Pages.

## Versioning and releases

Versions follow [Semantic Versioning](https://semver.org/). To release, update
`version` in `cars_manager/pubspec.yaml` and `CHANGELOG.md`, then push a tag:

```bash
git tag v2.0.5
git push origin main --tags
```

The Release workflow runs the tests, builds the APKs and the web app, and
publishes the APKs to a GitHub release. Tags like `v2.0.5-beta.1` publish a
beta.

## Configuration

| File                                       | Purpose                                                 |
| ------------------------------------------ | ------------------------------------------------------- |
| `cars_manager/pubspec.yaml`                | Flutter dependencies, assets, version, package metadata |
| `cars_manager/flutter_launcher_icons.yaml` | Launcher icon generation settings                       |
| `cars_manager/flutter_native_splash.yaml`  | Native splash screen generation settings                |
| `cars_manager/l10n.yaml`                   | Localization generation settings                        |
| `cars_manager/assets/data/cars.json`       | Seed/sample vehicle data                                |
| `cars_manager/lib/l10n/app_en.arb`         | English strings                                         |
| `cars_manager/lib/l10n/app_it.arb`         | Italian strings                                         |

Regenerate launcher icons:

```bash
cd cars_manager
dart run flutter_launcher_icons
```

Regenerate splash screens:

```bash
cd cars_manager
dart run flutter_native_splash:create --path=flutter_native_splash.yaml
```

## Documentation

| Document                                       | Covers                                     |
| ---------------------------------------------- | ------------------------------------------ |
| [ARCHITECTURE.md](./ARCHITECTURE.md)           | Technology choices, layers, and data flow  |
| [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)         | Brand, colours, typography, and components |
| [ENVIRONMENT_SETUP.md](./ENVIRONMENT_SETUP.md) | Installing Flutter and the platform SDKs   |
| [CHANGELOG.md](./CHANGELOG.md)                 | Changes in every version                   |

## Project Structure

```text
CarsManager/
├── .github/
│   └── workflows/                 # CI, release, and web deploy workflows
├── cars_manager/
│   ├── android/                   # Android runner project
│   ├── ios/                       # iOS runner project
│   ├── linux/                     # Linux runner project
│   ├── macos/                     # macOS runner project
│   ├── web/                       # Web runner assets and manifest
│   ├── windows/                   # Windows runner project
│   ├── assets/
│   │   ├── data/                  # Seed data
│   │   └── icons/                 # App logo and SVG category icons
│   ├── lib/
│   │   ├── app/                   # App root, router, app-level state
│   │   ├── core/                  # Theme, services, storage, utilities
│   │   ├── design_system/         # Shared atoms, molecules, charts, organisms
│   │   ├── features/              # Home, garage, analytics, settings, onboarding
│   │   ├── l10n/                  # ARB files and generated localizations
│   │   ├── models/                # Domain models
│   │   ├── presentation/          # Shared presentation widgets and migrated pages
│   │   └── main.dart              # Application bootstrap
│   ├── test/                      # Unit and widget tests
│   └── integration_test/          # Integration smoke tests
├── scripts/                       # Repository helper scripts
├── package.json                   # Root automation scripts
└── README.md
```

## Credits

- The font is [Inter](https://rsms.me/inter/), loaded through
  [google_fonts](https://pub.dev/packages/google_fonts) under the
  [SIL Open Font License](https://openfontlicense.org/).
- Country flags come from the [country_flags](https://pub.dev/packages/country_flags)
  package (MIT).
- Charts are drawn with [fl_chart](https://pub.dev/packages/fl_chart) (MIT), and
  animations use [flutter_animate](https://pub.dev/packages/flutter_animate)
  (BSD-3-Clause).
- Car makes and models named in the app are trademarks of their owners.

## License

[MIT](./LICENSE)
