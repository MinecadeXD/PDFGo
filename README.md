> [!WARNING]
> **This repository has been archived and is no longer maintained.**
>
> This project has been discontinued due to a lack of time and interest in continuing its development and maintenance.
>
> The repository is preserved in its current state for reference purposes. However, **there is no guarantee that the project will work as intended.** It may contain outdated code, unresolved issues, or compatibility problems.
>
> No further updates, bug fixes, or support should be expected.
>
> **Use at your own discretion.**


# PDFGo

PDFGo is an Android PDF reader built with **Kotlin** and **Jetpack Compose**. It is designed around a focused reading flow: open a PDF from a direct web link, read it in a dedicated viewer, and resume from where you left off.

> **Project status:** The repository contains an in-progress Android application. There is no published release yet; the GitHub Actions workflow currently produces a debug APK artifact for testing.

## Features

- **Open PDFs from links** — paste a direct `http://` or `https://` PDF URL.
- **PDF rendering** — uses Android's native `PdfRenderer` when the document can be rendered locally, with a WebView-based fallback.
- **Reading controls** — page navigation, fullscreen mode, pinch-to-zoom, double-tap zoom, and adjustable page spacing.
- **Text search** — search document text and navigate between matches. Search uses Android's native PDF search API where available and a Kotlin-based fallback otherwise.
- **Download PDFs** — save the current document under `Downloads/PDFGo`.
- **Reading progress** — optionally save the last opened document and resume at the previous page.
- **Appearance and preferences** — system, light, and dark themes; keep-screen-awake and reading-position preferences.
- **Cache management** — remove the active document or clear cached PDF data.

## Requirements

The current project configuration uses:

- Android Studio with Android SDK support for **API 36.1**.
- **JDK 17**.
- **Gradle 9.3.1**.
- Minimum Android version: **Android 7.0 (API 24)**.
- Target Android version: **API 36**.

The project includes Gradle wrapper properties, but the `gradlew` and `gradlew.bat` launcher scripts are not currently tracked. Until those scripts are added, use a local Gradle 9.3.1 installation or build through an Android Studio setup configured to use that Gradle version.

## Build

1. Clone the repository:

   ```bash
   git clone https://github.com/MinecadeXD/PDFGo.git
   cd PDFGo
   ```

2. Open the project in Android Studio and allow Gradle to sync, or ensure JDK 17 and Gradle 9.3.1 are installed.

3. Build the debug APK:

   ```bash
   gradle --no-daemon assembleDebug
   ```

4. Find the generated APK at:

   ```text
   app/build/outputs/apk/debug/app-debug.apk
   ```

## GitHub Actions

The workflow at `.github/workflows/build.yml` runs on pushes to `main` and can also be started manually from the **Actions** tab.

It:
1. Checks out the repository.
2. Sets up Temurin JDK 17 and Gradle 9.3.1.
3. Creates a temporary debug keystore.
4. Builds the debug APK.
5. Uploads the APK as the `PDFGo-test-apk` workflow artifact.

This is a **debug/testing build**, not a signed production release. No release APK or GitHub Release is currently published.

## Project structure

```text
PDFGo/
├── .github/workflows/     # GitHub Actions build workflow
├── app/
│   ├── src/main/
│   │   ├── java/com/example/
│   │   │   ├── model/     # App and PDF state models
│   │   │   ├── ui/        # Jetpack Compose screens and dialogs
│   │   │   ├── util/      # PDF text-search helper
│   │   │   ├── viewmodel/ # PDF loading, reading and app state
│   │   │   └── MainActivity.kt
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── gradle.properties
└── settings.gradle.kts
```

## Limitations and notes

- PDFGo currently accepts **web links**; it does not expose a general file-picker workflow for opening arbitrary local PDFs.
- The password prompt currently present in the UI is **not a complete PDF password implementation**. Do not rely on it to unlock encrypted PDFs.
- Text search is best-effort. The fallback parser handles common PDF text-stream patterns and is not a complete PDF text-extraction engine; scanned/image-only PDFs will not become searchable through OCR.
- The current CI workflow builds a debug APK only. A production release needs a deliberate release-signing setup and a tested release build.

## Security and privacy

- PDFGo downloads the URL you provide to the device for local rendering and caching. Only open links to documents you trust.
- The app requests Internet and network-state permissions.
- Keep real API keys, signing credentials, and local configuration out of commits. The repository's `.gitignore` excludes `.env`, local Android configuration, and keystore files.
- The checked-in `.env.example` contains a placeholder value, not a usable API key.

## Contributing

Bug reports and focused pull requests are welcome. When reporting a problem, include your Android version, device details, steps to reproduce, and relevant build or runtime logs. Do not attach private PDFs or documents containing personal information.

## License

PDFGo is licensed under the [MIT License](LICENSE). You may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the conditions in the license.
