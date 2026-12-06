# FarmBasket

FarmBasket is a grocery-shopping app built with Kotlin Multiplatform and Compose Multiplatform. Android and iOS share the app's product catalog, UI, and shopping state; each platform keeps its own application entry point and launcher assets.

The app currently includes a searchable home screen, promotional carousel, category browsing, product cards, wishlist, quantity-adjustable cart, checkout feedback, and a profile screen with delivery-address editing.

## Screens

Screenshots below were captured from the running Android app on an emulator.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Home</strong><br>
      <img src="docs/screenshots/home.png" alt="FarmBasket home screen with search, promotions, categories, and products" width="320">
    </td>
    <td align="center" width="50%">
      <strong>Categories</strong><br>
      <img src="docs/screenshots/category.png" alt="FarmBasket category browser and product grid" width="320">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Wishlist</strong><br>
      <img src="docs/screenshots/wishlist.png" alt="FarmBasket wishlist with a saved product" width="320">
    </td>
    <td align="center" width="50%">
      <strong>Cart</strong><br>
      <img src="docs/screenshots/cart.png" alt="FarmBasket cart with item quantity controls and order total" width="320">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Profile</strong><br>
      <img src="docs/screenshots/profile.png" alt="FarmBasket profile and delivery-address settings" width="320">
    </td>
    <td align="center" width="50%">
      <strong>App icon</strong><br>
      <img src="docs/screenshots/farmbasket_icon.svg" alt="FarmBasket basket app icon" width="180">
    </td>
  </tr>
</table>

## Project structure

| Path | Purpose |
| --- | --- |
| `androidApp/` | Android application entry point, manifest, and launcher resources |
| `iosApp/` | Xcode project, SwiftUI entry point, and iOS app icon |
| `shared/src/commonMain/` | Shared Compose UI, domain models, view model, repository, and product catalog |
| `shared/src/commonTest/` | Kotlin common tests |
| `shared/src/androidHostTest/` | Android host-side tests |
| `shared/src/androidDeviceTest/` | Android emulator/device UI tests |
| `shared/src/iosTest/` | iOS simulator tests |
| `shared/src/commonMain/.../presentation/screens/` | Home, category, cart, wishlist, and profile screens |
| `shared/src/commonMain/.../presentation/previews/` | Compose previews and their sample data |
| `assets/branding/` | Canonical SVG app icon and icon-generation instructions |
| `.github/workflows/android-ci.yml` | Pull-request and main-branch Android CI |

## Requirements

- JDK 21 (the Gradle daemon toolchain is configured for Java 21)
- Android Studio with the Android SDK and an emulator or connected Android device
- Xcode and its iOS Simulator SDK to build or run the iOS app (macOS only)

The project uses Android `minSdk 26`, `compileSdk 37.1`, and `targetSdk 37`. Gradle Wrapper downloads the configured Gradle distribution automatically on first use.

## Build and run

Run commands from the repository root:

```shell
# List projects and available tasks
./gradlew projects
./gradlew tasks --all

# Build the Android debug app
./gradlew :androidApp:assembleDebug

# Install and launch the debug app on a connected device/emulator
./gradlew :androidApp:installDebug
adb shell monkey -p com.yogesh.farmbasketcopilot 1

# Build the iOS simulator framework for Apple Silicon
./gradlew :shared:linkDebugFrameworkIosSimulatorArm64
```

To run the iOS application, open `iosApp/iosApp.xcodeproj` in Xcode, select an iOS Simulator destination, and run the `iosApp` scheme.

## Tests and coverage

```shell
# Shared Android host-side tests
./gradlew :shared:testAndroidHostTest

# Shared iOS Simulator tests (macOS with Xcode)
./gradlew :shared:iosSimulatorArm64Test

# Android UI/instrumentation tests (requires a running emulator or connected device)
./gradlew :shared:connectedAndroidDeviceTest

# Android app's debug unit-test task
./gradlew :androidApp:testDebugUnitTest

# Run shared Android host tests and print JaCoCo totals in the terminal
./gradlew jacocoTestReport
```

JaCoCo also writes HTML and XML reports to `shared/build/reports/jacoco/jacocoTestReport/`. Coverage is currently 0%: the existing host tests are placeholders and do not exercise production code. Add tests that execute app logic to produce meaningful coverage.

## Formatting, analysis, lint, and CI

```shell
# Check Kotlin formatting
./gradlew :shared:ktlintCheck :androidApp:ktlintCheck

# Format Kotlin sources and Gradle Kotlin scripts
./gradlew :shared:ktlintFormat :androidApp:ktlintFormat

# Run Detekt; Markdown findings are also printed in the terminal
./gradlew detekt

# Run Android lint
./gradlew :androidApp:lintDebug

# Run the CI static checks together
./gradlew detekt :shared:ktlintCheck :androidApp:ktlintCheck :androidApp:lintDebug

# Run all verification tasks attached to the Gradle check lifecycle
./gradlew check
```

Detekt reports are saved under each module's `build/reports/detekt/`. The GitHub Actions workflow runs Detekt, ktlint, Android lint, host and emulator tests, and an Android debug build for pull requests and pushes to `main` or `master`.

Other useful Gradle commands:

```shell
./gradlew clean                 # Remove generated build outputs
./gradlew build                 # Build and test the project
./gradlew help                  # Show Gradle help
./gradlew :shared:tasks --all   # List tasks for the shared module
```

Gradle's task catalog depends on the configured platform and build variants. Use `./gradlew tasks --all` for the complete task list available in the current environment.

## Toolchain versions

Versions below are read from the Gradle wrapper and version catalog in this repository.

| Component | Version |
| --- | --- |
| Gradle Wrapper | 9.9.3 |
| Android Gradle Plugin | 9.2.1 |
| Kotlin | 2.4.21 |
| Compose Multiplatform | 1.13.0 |
| ktlint Gradle plugin | 14.2.0 |
| Detekt Gradle plugin | 2.0.0-alpha.7 |
| Java toolchain | 21 |
| Android app version | 1.0 (`versionCode` 1) |

## GitHub Copilot provenance

Per the project author's description, the application source and project configuration were generated with GitHub Copilot. The product artwork used for the app icon was supplied as project input; the SVG repair and platform icon assets are maintained in `assets/branding/`.

The repository does not record a GitHub Copilot client/build version or a fixed model identifier. Copilot model selection can depend on the product settings and session, so this README intentionally does not claim a specific model version. The language and build-tool versions above are the versions actually pinned by this project, not Copilot versions.
