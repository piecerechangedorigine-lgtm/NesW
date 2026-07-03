# Android App Starter

A production-ready Android application template built with **Jetpack Compose** and **Kotlin**.

## Features

- **Jetpack Compose**: Modern UI toolkit for native Android.
- **Material 3**: Latest Material Design components and styling.
- **MVVM Architecture**: Clean separation of concerns.
- **Secrets Management**: Integrated secrets handling via `.env` files.
- **Testing**: Ready-to-go Robolectric and Roborazzi setup for JVM-based unit and screenshot testing.

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   ```
2. **Open in AI Studio or Android Studio**:
   Import the project using the Gradle build files.
3. **Set up Secrets**:
   Copy `.env.example` to `.env` and add your API keys (e.g., `GEMINI_API_KEY`).

## Project Structure

- `app/`: Main application module.
  - `src/main/java/`: Kotlin source files.
  - `src/main/res/`: Android resources (layouts, drawables, values).
  - `src/test/`: Unit and Robolectric tests.
- `gradle/`: Gradle wrapper and version catalogs.

## Build and Run

To build the project, run:
```bash
./gradlew assembleDebug
```

To run tests:
```bash
./gradlew test
```

## Deployment

This project is optimized for deployment via **AI Studio**. You can push directly to GitHub using the **Push to GitHub** feature in the AI Studio interface.
