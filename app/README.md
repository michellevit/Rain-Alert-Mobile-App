# Rain App

![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF.svg)
![Android](https://img.shields.io/badge/Android-16+-3DDC84.svg)
![Gradle](https://img.shields.io/badge/Gradle-8.x-02303A.svg)

A script which intakes Amazon's weekly order requests, and output the total inventory requested. If the total inventory requested is not available, the user can input their actual inventory and their minimum order value, and then the script will cancel units from orders selectively in order to maximize the total profit.

## Table of Contents

* [How It Works](#how-it-works)
* [File Overview](#file-overview)
* [Making Changes](#making-changes)

    * [Before You Make a Change](#before-you-make-a-change)
    * [Running the App](#running-the-app)
* [Roadmap](#roadmap)

## How It Works

This project is an Android app that will notify the user when rain is likely.

The app is written in Kotlin using Android Studio and runs directly on an Android phone.

The general flow will be:

* Check the weather forecast.
* Determine whether rain is likely based on a configurable threshold.
* Notify the user if rain is expected.

The project is being built incrementally, with each feature added and tested before moving on to the next.

## File Overview

### `app/`

Contains the Android application source code, resources, and configuration files.

### `MainActivity.kt`

The application's main entry point. This is where the app starts when it is opened.

### `AndroidManifest.xml`

Defines application settings, permissions, and the app's entry point.

### `res/`

Contains application resources such as strings, colors, themes, icons, and images.

### `build.gradle.kts`

Gradle build configuration used to compile the application and manage dependencies.

## Making Changes

### Before You Make a Change

* Pull the latest changes before starting work.

```bash
git pull
```

* Build and run the application after each logical change.
* Commit small, self-contained changes with descriptive commit messages.

### Running the App

1. Connect the Android device using USB.
2. Enable USB Debugging.
3. Open the project in Android Studio.
4. Select the connected device.
5. Click **Run**.

After development:

* Turn off USB Debugging.
* Optionally revoke USB debugging authorizations.
* Disconnect the device.

## Roadmap

* Display a custom home screen.
* Retrieve weather data from a weather API.
* Display the chance of rain.
* Store user preferences.
* Run weather checks in the background.
* Send notifications when rain is likely.
* Polish the user interface.
