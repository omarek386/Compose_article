<div align="center">

<!-- Branded Dark Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=220&section=header&text=Compose%20Article&fontSize=46&fontColor=F0F6FC&fontAlignY=38&desc=Jetpack%20Compose%20%26%20Material%203%20Article%20Screen%20for%20Android&descSize=17&descColor=DCE8EE&descAlignY=60&animation=fadeIn" alt="Compose Article Header" width="100%" />

<!-- Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/Kotlin-2.0.21-396685?style=for-the-badge&logo=kotlin&logoColor=79ADAD&labelColor=21384A" alt="Kotlin 2.0.21" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-BOM%202024.09.00-396685?style=for-the-badge&logo=jetpackcompose&logoColor=79ADAD&labelColor=21384A" alt="Jetpack Compose BOM 2024.09.00" />
  <img src="https://img.shields.io/badge/Material%203-Dynamic%20Color-396685?style=for-the-badge&logo=materialdesign&logoColor=79ADAD&labelColor=21384A" alt="Material 3" />
  <img src="https://img.shields.io/badge/Android-API%2024--36-396685?style=for-the-badge&logo=android&logoColor=79ADAD&labelColor=21384A" alt="Android API 24 to 36" />
  <img src="https://img.shields.io/badge/Gradle-8.13%20Kotlin%20DSL-396685?style=for-the-badge&logo=gradle&logoColor=79ADAD&labelColor=21384A" alt="Gradle 8.13 Kotlin DSL" />
  <img src="https://img.shields.io/badge/AGP-8.13.0-396685?style=for-the-badge&logo=androidstudio&logoColor=79ADAD&labelColor=21384A" alt="Android Gradle Plugin 8.13.0" />
</p>

<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#testing">Testing</a> •
  <a href="#author">Author</a>
</p>

</div>

---

## Overview

**Compose Article** (`com.example.composearticle`) is a native Android application built with **Kotlin**, **Jetpack Compose**, and **Material 3**. It implements a single-screen article reader layout introducing Jetpack Compose and declarative `@Composable` UI construction, following the Android Basics with Compose article exercise.

The app launches directly into `MainActivity`, enables edge-to-edge rendering, wraps the UI in a Material 3 `Scaffold` with adaptive theming (`ComposeArticleTheme`), and renders a top header illustration (`bg_compose_background`) above structured, justified article copy.

---

## Features

- **Declarative Article Layout (`Greeting` Composable)**
  - Displays the `bg_compose_background` header illustration (`app/src/main/res/drawable-nodpi/bg_compose_background.png`) inside a vertical `Column`.
  - Renders a `24.sp` article headline (`"Jetpack Compose tutorial"`) with `16.dp` padding, followed by two `TextAlign.Justify` body paragraphs explaining Jetpack Compose and `@Composable` functions.
- **Edge-to-Edge Window Support**
  - Calls `enableEdgeToEdge()` in `MainActivity.onCreate()` and applies `Scaffold`'s `innerPadding` to keep content clear of system bars.
- **Adaptive Material 3 Theming (`ComposeArticleTheme`)**
  - Automatically follows system dark/light mode via `isSystemInDarkTheme()`.
  - Enables Material You dynamic color palettes on Android 12+ (`Build.VERSION_CODES.S` and higher) using `dynamicDarkColorScheme` and `dynamicLightColorScheme`, falling back to custom `DarkColorScheme` and `LightColorScheme` definitions in `Color.kt`.
- **Material 3 Typography**
  - Configures the app `Typography` in `Type.kt` (`bodyLarge`: `16.sp`, `24.sp` line height, `0.5.sp` letter spacing).
- **Compose Preview Support**
  - Includes `GreetingPreview` annotated with `@Preview(showBackground = true)` for design-time inspection in Android Studio.
- **Version Catalog & Kotlin DSL Build**
  - Manages all plugins and dependencies centrally in `gradle/libs.versions.toml` with Gradle Kotlin DSL (`.kts`) and non-transitive R classes enabled (`android.nonTransitiveRClass=true`).

---

## Tech Stack

| Category | Technology | Version / Configuration |
| :--- | :--- | :--- |
| **Language** | Kotlin + Kotlin Compose Compiler Plugin | `2.0.21` (JVM Target `11`) |
| **UI Toolkit** | Jetpack Compose (`ui`, `ui-graphics`, `ui-tooling-preview`) | Compose BOM `2024.09.00` |
| **Design System** | Material 3 (`androidx.compose.material3`) | Managed by Compose BOM |
| **AndroidX Core** | `core-ktx`, `lifecycle-runtime-ktx`, `activity-compose` | `1.17.0` / `2.9.4` / `1.11.0` |
| **Android SDK** | `minSdk` / `compileSdk` / `targetSdk` | `24` (Android 7.0) / `36` / `36` |
| **Build System** | Gradle Wrapper (Kotlin DSL) & Android Gradle Plugin | Gradle `8.13` / AGP `8.13.0` |
| **Testing** | JUnit 4, AndroidX JUnit, Espresso Core, Compose UI Test | `4.13.2` / `1.3.0` / `3.7.0` / BOM |

---

## Project Structure

```text
Compose_article/
├── app/
│   ├── build.gradle.kts                                        # App module config (SDK 24–36, Compose, dependencies)
│   ├── proguard-rules.pro                                      # ProGuard / R8 rules
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml                             # App manifest & MainActivity launcher entry
│       │   ├── java/com/example/composearticle/
│       │   │   ├── MainActivity.kt                             # Entry activity, Greeting composable & GreetingPreview
│       │   │   └── ui/theme/
│       │   │       ├── Color.kt                                # Light & dark fallback color tokens
│       │   │       ├── Theme.kt                                # ComposeArticleTheme with dynamic color support
│       │   │       └── Type.kt                                 # Material 3 Typography definition
│       │   └── res/
│       │       ├── drawable/                                   # Adaptive launcher icon foreground/background vectors
│       │       ├── drawable-nodpi/bg_compose_background.png    # Article header banner graphic
│       │       ├── mipmap-*/                                   # Launcher icon assets across densities
│       │       ├── values/                                     # app_name, colors.xml, Theme.ComposeArticle
│       │       └── xml/                                        # Backup & data extraction rules
│       ├── test/java/com/example/composearticle/
│       │   └── ExampleUnitTest.kt                              # Starter JUnit 4 local unit test
│       └── androidTest/java/com/example/composearticle/
│           └── ExampleInstrumentedTest.kt                      # Starter instrumented test verifying package name
├── gradle/
│   ├── libs.versions.toml                                      # Centralized Gradle Version Catalog
│   └── wrapper/
│       ├── gradle-wrapper.jar                                  # Gradle Wrapper binary
│       └── gradle-wrapper.properties                           # Gradle 8.13 distribution configuration
├── build.gradle.kts                                            # Top-level plugin declarations
├── settings.gradle.kts                                         # Repository resolution & :app module inclusion
├── gradle.properties                                           # JVM args, AndroidX, official Kotlin style, non-transitive R
├── gradlew                                                     # Unix Gradle Wrapper script
└── gradlew.bat                                                 # Windows Gradle Wrapper script
```

---

## Getting Started

### Prerequisites

- **Android Studio** with support for **AGP `8.13.0`** and **Android SDK Platform 36** (`compileSdk = 36`, `targetSdk = 36`).
- **JDK 17+** for running Gradle `8.13` / AGP `8.13.0` (bundled with modern Android Studio; bytecode targets Java `11`).
- An **Android Emulator** or physical Android device running **Android 7.0 (API 24) or higher**.

### 1. Clone the Repository

```bash
git clone https://github.com/omarek386/Compose_article.git
cd Compose_article
```

### 2. Run in Android Studio

1. Open **Android Studio** and select **File → Open**, then choose the cloned `Compose_article` directory.
2. Wait for **Gradle Sync** to finish resolving dependencies from `gradle/libs.versions.toml`.
3. Select an Android Emulator or connected physical device (API `24`+).
4. Click **Run** for the `app` configuration.

### 3. Build from the Command Line

**macOS / Linux:**

> Note: `gradlew` is stored without the executable bit set in the repository, so grant execute permission once (or run via `bash ./gradlew`).

```bash
chmod +x gradlew
./gradlew assembleDebug
```

**Windows (Command Prompt / PowerShell):**

```bat
gradlew.bat assembleDebug
```

---

## Testing

The repository includes starter local unit and instrumented tests under `app/src/test` and `app/src/androidTest`:

- **Local unit tests** (`ExampleUnitTest.kt`):
  ```bash
  ./gradlew testDebugUnitTest
  ```
- **Instrumented tests** (`ExampleInstrumentedTest.kt` — requires a connected device or running emulator):
  ```bash
  ./gradlew connectedDebugAndroidTest
  ```

*(On Windows, replace `./gradlew` with `gradlew.bat`.)*

---

## Author

<div align="center">

### **Omar Khalifa**
**Mobile & Full-Stack Developer** · Alexandria, Egypt

<p>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&logo=googlechrome&logoColor=79ADAD&labelColor=21384A" alt="Portfolio" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=79ADAD&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-396685?style=for-the-badge&logo=gmail&logoColor=79ADAD&labelColor=21384A" alt="Email" />
  </a>
</p>

<!-- Branded Dark Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=110&section=footer&text=Compose%20Article%20%E2%80%A2%20Built%20with%20Jetpack%20Compose&fontSize=15&fontColor=F0F6FC&fontAlignY=70" alt="Compose Article Footer" width="100%" />

</div>
