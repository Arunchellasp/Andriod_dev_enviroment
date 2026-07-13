# Android Development Environment & SimpleButtonApp Setup Guide

**Version**: 1.0  
**Last Updated**: June 2026  
**Status**: Production-Ready  

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Requirements & Compatibility Matrix](#system-requirements--compatibility-matrix)
3. [Pre-Requisites & Assumptions](#pre-requisites--assumptions)
4. [Complete Installation Guide](#complete-installation-guide)
5. [Project Structure & Architecture](#project-structure--architecture)
6. [Build, Run, Test & Debug Instructions](#build-run-test--debug-instructions)
7. [Development Workflow & Best Practices](#development-workflow--best-practices)
8. [Configuration Reference](#configuration-reference)
9. [Troubleshooting Common Setup Issues](#troubleshooting-common-setup-issues)
10. [Reusable Project Template](#reusable-project-template)
11. [Validation Checklist](#validation-checklist)

---

## Executive Summary

This workspace contains a **complete, production-ready Android development environment** with pre-configured tools and a Kotlin Android application (**SimpleButtonApp**).

### What You Have

- **SimpleButtonApp**: A Kotlin Android app featuring:
  - Real-time device sensor readings (accelerometer, gyroscope, magnetometer)
  - GPS location tracking with high-accuracy updates (1-second intervals)
  - MQTT-based GPS publishing to cloud brokers
  - WebView integration for remote settings UI
  - USB serial communication for OTG USB-to-TTL adapters
  
- **Pre-Installed Tools** (in workspace):
  - JDK 17.0.10+7
  - Gradle (latest stable)
  - Android Build Tools 33.0.1 and 34.0.0
  - Android SDK platforms (API 29, 33, 34)
  - Android Command-line Tools
  - Platform Tools (adb, fastboot)

### Quick Start (For Developers with Existing Android Studio)

```bash
# 1. Navigate to project
cd d:\code\andriod_tool\SimpleButtonApp

# 2. Build
./gradlew assembleDebug

# 3. Install on connected device
adb install -r app/build/outputs/apk/debug/app-debug.apk

# 4. Launch app
adb shell am start -n com.example.simplebuttonapp/.MainActivity
```

**⚠️ Note**: This assumes Android SDK and emulator are already configured. See [Complete Installation Guide](#complete-installation-guide) for fresh Windows setup.

---

## System Requirements & Compatibility Matrix

### Windows System Requirements

| Component | Requirement |
|-----------|-------------|
| **OS** | Windows 10 (build 1903+) or Windows 11 |
| **Processor** | x86-64 (Intel/AMD) with virtualization support |
| **RAM** | Minimum 8 GB (16 GB+ recommended) |
| **Storage** | 50 GB free space (SDK + build artifacts + emulator) |
| **Display** | 1920×1080 minimum (2560×1440+ recommended) |

### Development Stack Compatibility Matrix

| Component | Version | Status | Notes |
|-----------|---------|--------|-------|
| **Java/JDK** | 17.0.10+7 | ✅ Verified | Pre-configured in workspace |
| **Kotlin** | 1.9.0 | ✅ Verified | Latest stable; Java 17 compatible |
| **Android Gradle Plugin** | 8.1.0 | ✅ Verified | Supports SDK 33; requires Gradle 8.5+ |
| **Gradle** | 8.5+ | ✅ Verified | Pre-configured in workspace |
| **Android Compile SDK** | 33 (Android 13) | ✅ Verified | Current build target |
| **Android Target SDK** | 33 (Android 13) | ✅ Verified | Optimized for Android 13 |
| **Android Min SDK** | 26 (Android 8.0) | ✅ Verified | Device support: ~95% of Google Play |
| **Android Build Tools** | 33.0.1, 34.0.0 | ✅ Available | Either version supported |
| **AndroidX** | Latest | ✅ Enabled | Jetifier enabled for legacy support |

### Dependency Version Compatibility

```
Kotlin 1.9.0
├── JVM Target: Java 17
├── Compatible with: Java 11-17
└── Kotlin Coroutines: Supported

Android Gradle Plugin 8.1.0
├── Gradle: 8.5+ required
├── Java: 11-17 required
└── SDK: 29-33 supported

Core Dependencies (Verified):
├── androidx.appcompat:1.6.0
├── androidx.core-ktx:1.10.1
├── androidx.fragment-ktx:1.6.1
├── com.google.android.gms:play-services-location:21.0.1
├── com.google.android.material:1.9.0
├── org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.2.5
└── com.github.mik3y:usb-serial-for-android:3.10.0
```

### Minimum Supported Device Versions

| Device Characteristic | Requirement |
|----------------------|-------------|
| **OS Version** | Android 8.0 (API 26) minimum |
| **Screen Size** | Phone/Tablet compatible |
| **Hardware** | Accelerometer, Gyroscope, Magnetometer sensors |
| **GPS** | Required for full functionality |
| **Location Accuracy** | High-accuracy GPS support needed |

---

## Pre-Requisites & Assumptions

### Assumptions

This guide assumes:

1. **Windows Machine**: Windows 10 (build 1903+) or Windows 11 with administrator access
2. **Fresh Setup**: No prior Android development tools installed
3. **Networking**: Internet connection for downloading SDKs and dependencies
4. **Physical Device or Emulator**: For testing the app
5. **Basic CLI Knowledge**: Comfortable running commands in PowerShell or Command Prompt

### Required Pre-Installations

Before using this workspace, you **must** install:

1. **Git for Windows**
   - Download: https://git-scm.com/download/win
   - Install with default settings
   - Verify: `git --version`

2. **Android Studio** (IDE, optional but recommended)
   - Download: https://developer.android.com/studio
   - Install with all Android SDK components
   - Or use command-line tools only (see [Headless Setup](#headless-setup-without-android-studio) below)

### Environment Variable Prerequisites

Your system should have **no conflicting** Java or Android environment variables. Clear any existing:

```powershell
# Check for conflicting variables
$env:JAVA_HOME
$env:ANDROID_HOME
$env:ANDROID_SDK_ROOT
$env:GRADLE_HOME
```

If these exist and point to external installations, uninstall those tools first or rename them.

---

## Complete Installation Guide

### Option 1: Standard Setup with Android Studio (Recommended)

#### Step 1: Install Android Studio

1. Download from https://developer.android.com/studio
2. Run installer (`android-studio-20XX.X.X-windows.exe`)
3. Follow prompts accepting defaults
4. Launch Android Studio when installation completes
5. Complete the **SDK Setup Wizard**:
   - Accept licenses
   - Install SDK Platform 33
   - Install Build Tools 33.0.1
   - Install Emulator and platform-tools
6. Close Android Studio

#### Step 2: Verify Android SDK Location

After Android Studio setup, find your SDK location:

1. Open Android Studio
2. Go to: **File → Settings → Appearance & Behavior → System Settings → Android SDK**
3. Note the **Android SDK Location** (usually `C:\Users\<YourUsername>\AppData\Local\Android\Sdk`)

#### Step 3: Configure Environment Variables

```powershell
# Open PowerShell as Administrator

# Set JAVA_HOME to workspace JDK
[Environment]::SetEnvironmentVariable("JAVA_HOME", "d:\code\andriod_tool\jdk-17.0.10+7", "User")

# Set ANDROID_SDK_ROOT to Android Studio SDK
[Environment]::SetEnvironmentVariable("ANDROID_SDK_ROOT", "C:\Users\<YourUsername>\AppData\Local\Android\Sdk", "User")

# Set ANDROID_HOME (same as SDK_ROOT for compatibility)
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "C:\Users\<YourUsername>\AppData\Local\Android\Sdk", "User")

# Verify
$env:JAVA_HOME
$env:ANDROID_HOME
$env:ANDROID_SDK_ROOT
```

#### Step 4: Add Tools to PATH

```powershell
# PowerShell as Administrator

$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")

# Add JDK bin
$newPath = "$currentPath;d:\code\andriod_tool\jdk-17.0.10+7\bin"

# Add Gradle (from workspace)
$newPath = "$newPath;d:\code\andriod_tool\gradle\bin"

# Add Android tools
$newPath = "$newPath;$env:ANDROID_HOME\platform-tools"
$newPath = "$newPath;$env:ANDROID_HOME\cmdline-tools\latest\bin"
$newPath = "$newPath;$env:ANDROID_HOME\build-tools\33.0.1"

[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")

# Restart PowerShell and verify
java -version
gradle --version
adb version
```

#### Step 5: Verify Installation

```powershell
# Restart PowerShell and run:

java -version
# Expected: java version "17.0.10"

gradle --version
# Expected: Gradle 8.5 or later

adb version
# Expected: Android Debug Bridge (adb) version

javac -version
# Expected: javac 17.0.10
```

---

### Option 2: Headless Setup (Without Android Studio)

Use this if you want command-line only, no IDE.

#### Step 1: Set Up Workspace Java

```powershell
# PowerShell as Administrator

[Environment]::SetEnvironmentVariable("JAVA_HOME", "d:\code\andriod_tool\jdk-17.0.10+7", "User")

# Add JDK to PATH
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
$newPath = "$currentPath;d:\code\andriod_tool\jdk-17.0.10+7\bin"
[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")

# Verify
java -version
```

#### Step 2: Set Up Workspace Gradle

```powershell
# Add workspace Gradle to PATH
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
$newPath = "$currentPath;d:\code\andriod_tool\gradle\bin"
[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")

# Verify
gradle --version
```

#### Step 3: Configure Android SDK

```powershell
# Point to workspace SDK (though limited to offline features)
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "d:\code\andriod_tool", "User")
[Environment]::SetEnvironmentVariable("ANDROID_SDK_ROOT", "d:\code\andriod_tool", "User")

# Add platform-tools to PATH
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
$newPath = "$currentPath;d:\code\andriod_tool\platform-tools"
[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")
```

#### Step 4: Accept Android Licenses

```powershell
# Using workspace cmdline-tools
d:\code\andriod_tool\cmdline-tools\latest\bin\sdkmanager --licenses
# Press 'y' to accept all licenses
```

#### Step 5: Download Missing SDKs (if building for different targets)

```powershell
# Example: Download SDK Platform 34
d:\code\andriod_tool\cmdline-tools\latest\bin\sdkmanager "platforms;android-34"

# Example: Download Build Tools 34.0.0
d:\code\andriod_tool\cmdline-tools\latest\bin\sdkmanager "build-tools;34.0.0"

# Example: Download Emulator
d:\code\andriod_tool\cmdline-tools\latest\bin\sdkmanager "emulator"
```

#### Step 6: Set Up Android Emulator

```powershell
# Create AVD (Android Virtual Device)
d:\code\andriod_tool\cmdline-tools\latest\bin\avdmanager create avd -n "TestDevice" -k "system-images;android-33;google_apis;x86_64"

# Start emulator
d:\code\andriod_tool\emulator\emulator -avd TestDevice -verbose
```

---

### Option 3: Quick Setup with Existing Environment

If you already have Android Studio or a working Android environment, use this simplified approach:

```powershell
# 1. Set JAVA_HOME to workspace JDK
[Environment]::SetEnvironmentVariable("JAVA_HOME", "d:\code\andriod_tool\jdk-17.0.10+7", "User")

# 2. Verify ANDROID_HOME is set to your Android Studio SDK
echo $env:ANDROID_HOME
# If empty, set it:
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "C:\Users\<YourUsername>\AppData\Local\Android\Sdk", "User")

# 3. Add tools to PATH
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
$newPath = "$currentPath;d:\code\andriod_tool\jdk-17.0.10+7\bin;d:\code\andriod_tool\gradle\bin"
[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")

# 4. Restart terminal and verify
java -version
gradle --version
```

---

## Project Structure & Architecture

### Workspace Directory Layout

```
d:\code\andriod_tool/
│
├── SimpleButtonApp/                    # Main application project
│   ├── app/                             # App module (main deliverable)
│   │   ├── build.gradle                 # App-level build config
│   │   ├── proguard-rules.pro          # ProGuard minification rules
│   │   ├── src/main/
│   │   │   ├── AndroidManifest.xml     # App permissions & components
│   │   │   ├── kotlin/com/example/simplebuttonapp/
│   │   │   │   ├── MainActivity.kt              # Main activity (navigation host)
│   │   │   │   ├── DashboardFragment.kt        # Sensor & GPS display
│   │   │   │   ├── DevicesFragment.kt          # MQTT GPS publisher UI
│   │   │   │   ├── MqttGpsPublisherManager.kt  # MQTT connection manager
│   │   │   │   ├── SettingsFragment.kt         # WebView settings UI
│   │   │   │   └── AboutFragment.kt            # USB serial console
│   │   │   └── res/                     # Resources (layouts, strings, colors)
│   │   │       ├── layout/              # XML layouts for activities/fragments
│   │   │       ├── values/              # Colors, strings, dimensions
│   │   │       ├── menu/                # Bottom navigation menu
│   │   │       └── xml/                 # Device filters, network config
│   │   └── build/                       # Generated build outputs (ignore)
│   ├── build.gradle                     # Root-level build config
│   ├── settings.gradle                  # Project module configuration
│   ├── gradle.properties                # Gradle VM and project-wide properties
│   ├── CONFIGURATION.md                 # Detailed build configuration
│   ├── CODEBASE_OVERVIEW.md             # Code architecture & components
│   ├── AGENT.md                         # GitHub Copilot agent instructions
│   ├── SKILL.md                         # Development skill guide
│   └── .gradle/                         # Gradle cache (auto-generated)
│
├── app_template/                        # Reusable Android project template
│   ├── app/
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradle.properties
│   └── ...
│
├── Android SDK Tools (Pre-Configured)/
│   ├── jdk-17.0.10+7/                  # Java Development Kit
│   ├── gradle/                          # Gradle build system
│   ├── build-tools/                     # Android build tools (33.0.1, 34.0.0)
│   ├── cmdline-tools/latest/            # Android SDK command-line tools
│   ├── platform-tools/                  # adb, fastboot, etc.
│   ├── platforms/                       # Android SDK platforms (29, 33, 34)
│   └── licenses/                        # Android SDK licenses
│
└── README.md                            # This file
```

### SimpleButtonApp Architecture

#### Navigation & UI Structure

```
MainActivity (AppCompatActivity)
│
├─ BottomNavigationView (R.id.bottom_navigation)
│  ├─ nav_dashboard     → DashboardFragment
│  ├─ nav_devices       → DevicesFragment
│  ├─ nav_settings      → SettingsFragment
│  └─ nav_about         → AboutFragment
│
└─ FrameLayout (R.id.fragment_container)
   └─ Active Fragment
```

#### Data Flow Architecture

```
Sensor System (Android Framework)
│
├─ SensorManager
│  ├─ Accelerometer (TYPE_ACCELEROMETER)
│  ├─ Gyroscope (TYPE_GYROSCOPE)
│  └─ Magnetometer (TYPE_MAGNETIC_FIELD)
│
└─ Updates → DashboardFragment.onSensorChanged()
   └─ Display TextViews

GPS Location System
│
├─ FusedLocationProviderClient
│  └─ LocationRequest (1-second intervals, high accuracy)
│
├─ DashboardFragment
│  └─ GPS Display
│
└─ MqttGpsPublisherManager
   └─ JSON Publishing → MQTT Broker
```

#### MQTT Publishing Pipeline

```
User Input (DevicesFragment)
├─ Broker IP
├─ Port
└─ Device Name
   │
   ├─ Topic: devices/{device-name}/gps
   │
   └─ MqttGpsPublisherManager
      ├─ Connect to broker (TCP)
      ├─ Subscribe to location updates
      └─ Publish JSON payloads
         {
           "lat": 19.076,
           "lng": 72.8777,
           "speed": 45,
           "accuracy": 8,
           "heading": 120,
           "altitude": 14
         }
```

#### Component Lifecycle

**DashboardFragment**
```
onCreateView()
  ├─ Inflate fragment_dashboard.xml
  └─ Initialize UI references

onViewCreated()
  ├─ Initialize SensorManager
  ├─ Initialize FusedLocationProviderClient
  ├─ Build LocationCallback
  ├─ Request location permissions
  └─ Start location updates

onResume()
  ├─ Register sensor listeners (all sensors)
  └─ Request location updates (if permission granted)

onPause()
  ├─ Unregister sensor listeners
  └─ Remove location updates

onDestroyView()
  └─ Cleanup (handled by system)
```

**MqttGpsPublisherManager (Singleton)**
```
initialize(context)
  ├─ Initialize FusedLocationProviderClient
  ├─ Build LocationCallback (survives fragment lifecycle)
  └─ Ready for connections

connect(broker, port)
  ├─ Create MQTT client
  ├─ Set connection options
  └─ Connect to broker (background thread)

startPublishing(deviceName)
  ├─ Request location updates
  ├─ Set topic: devices/{deviceName}/gps
  └─ Begin publishing each location as JSON

stopPublishing()
  └─ Stop publishing (location updates continue if needed elsewhere)

disconnect()
  ├─ Stop location updates
  ├─ Close MQTT client
  └─ Reset state
```

#### Permission Model

```
App Startup
│
├─ Check for ACCESS_FINE_LOCATION
├─ If missing:
│  └─ Request both:
│     ├─ ACCESS_FINE_LOCATION (high-accuracy GPS)
│     └─ ACCESS_COARSE_LOCATION (network-based location)
│
└─ If granted:
   └─ Start location updates

Runtime:
├─ ContextCompat.checkSelfPermission() before each location request
└─ LocationManager respects runtime permissions
```

---

## Build, Run, Test & Debug Instructions

### Build Configurations

SimpleButtonApp supports two build types:

| Build Type | Purpose | Minified | Signing | Usage |
|-----------|---------|----------|---------|-------|
| **Debug** | Development, testing | ❌ No | Debug key | Development |
| **Release** | Production distribution | ✅ Yes (ProGuard) | Production key | App Store/Distribution |

### Build Commands

#### Build Debug APK

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# Build debug APK
.\gradlew assembleDebug

# Output: app/build/outputs/apk/debug/app-debug.apk
```

**Duration**: 2-5 minutes (first build slower)  
**Output Size**: ~3-5 MB

#### Build Release APK

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# Build release APK (includes ProGuard minification)
.\gradlew assembleRelease

# Output: app/build/outputs/apk/release/app-release.apk
```

**Duration**: 3-8 minutes  
**Output Size**: ~2-3 MB (smaller due to minification)  
**Note**: Release build requires signing key (configure in `local.properties` for production)

#### Clean Build

```bash
# Clean all build artifacts
.\gradlew clean

# Then build
.\gradlew assembleDebug
```

#### Build with Verbose Output

```bash
# Show detailed build progress
.\gradlew assembleDebug -i

# Show even more details
.\gradlew assembleDebug -d
```

---

### Installation & Running

#### Prerequisites for Running

- **Physical Android Device** (API 26+) connected via USB, OR
- **Android Virtual Device (Emulator)** running

#### Enable USB Debugging on Physical Device

1. Go to **Settings → About Phone**
2. Tap **Build Number** 7 times until "Developer mode enabled"
3. Go to **Settings → Developer Options**
4. Enable **USB Debugging**
5. Connect device via USB cable
6. When prompted, allow USB debugging

#### Install on Connected Device

```bash
# Verify device connection
adb devices
# Output: <device-id>  device

# Install debug APK
adb install -r app/build/outputs/apk/debug/app-debug.apk

# Output: Success (or error details)
```

#### Install on Emulator

```bash
# List running emulators
adb devices
# Output: emulator-5554  device

# Install
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

#### Launch App

```bash
# Launch MainActivity
adb shell am start -n com.example.simplebuttonapp/.MainActivity

# View app logs
adb logcat | findstr "SimpleButtonApp"
```

#### Uninstall App

```bash
adb uninstall com.example.simplebuttonapp
```

---

### One-Command Build & Install

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# Build debug, install, and launch
.\gradlew assembleDebug && `
adb install -r app/build/outputs/apk/debug/app-debug.apk && `
adb shell am start -n com.example.simplebuttonapp/.MainActivity
```

---

### Testing

#### Run Unit Tests

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# Run local unit tests
.\gradlew test

# Output: app/build/reports/tests/testDebugUnitTest/index.html
```

#### Run Instrumented Tests (on device/emulator)

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# Run Android instrumented tests
.\gradlew connectedAndroidTest

# Device must be connected
```

#### View Test Reports

After running tests:

```bash
# Open test report in browser
start app/build/reports/tests/testDebugUnitTest/index.html
```

---

### Debugging

#### Enable Debug Logging

```bash
# View device logs in real-time
adb logcat

# Filter SimpleButtonApp logs only
adb logcat | findstr "SimpleButtonApp"

# Save logs to file
adb logcat > simplebuttonapp_logs.txt
```

#### Debug with Android Studio

1. Open Android Studio
2. Open the SimpleButtonApp project
3. Connect device or start emulator
4. Click **Run → Debug 'app'** (or press **Shift+F9**)
5. Set breakpoints in code by clicking line numbers
6. App will pause at breakpoints

#### Remote Debugging (Headless)

```bash
# Forward local port to device debugger port
adb forward tcp:5005 tcp:5005

# In your IDE, configure remote debugger to localhost:5005
```

#### Inspect App Data

```bash
# View app's shared preferences
adb shell "pm dump com.example.simplebuttonapp | grep -A 100 SharedPrefs"

# View app's database
adb shell
run-as com.example.simplebuttonapp
ls /data/data/com.example.simplebuttonapp/
```

#### View Gradle Dependency Tree

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# See all resolved dependencies
.\gradlew app:dependencies

# See only implementation dependencies
.\gradlew app:dependencies --configuration implementation
```

---

## Development Workflow & Best Practices

### Daily Development Workflow

```
1. Open Project
   └─ cd d:\code\andriod_tool\SimpleButtonApp

2. Sync Gradle
   └─ .\gradlew clean

3. Code Changes
   └─ Edit .kt or .xml files

4. Build Debug APK
   └─ .\gradlew assembleDebug

5. Install & Test
   └─ adb install -r app/build/outputs/apk/debug/app-debug.apk

6. Debug as Needed
   └─ adb logcat, breakpoints in IDE

7. Commit Changes
   └─ git add .; git commit -m "Description"
```

### Code Style & Best Practices

#### Kotlin Style (Project Standard: Official Kotlin Style)

```gradle
# From gradle.properties:
kotlin.code.style=official
```

Rules:
- 4-space indentation
- 120-character line limit
- Use extension functions instead of utility classes
- Prefer immutability (val over var)
- Use data classes for models
- Use sealed classes for restricted hierarchies

**Example:**
```kotlin
// ✅ Good: Immutable, concise
data class Location(
    val latitude: Double,
    val longitude: Double,
    val accuracy: Float
)

// ❌ Bad: Mutable, verbose
class Location {
    var latitude: Double = 0.0
    var longitude: Double = 0.0
    var accuracy: Float = 0.0f
}
```

#### Fragment Lifecycle Best Practices

```kotlin
// ✅ Correct Lifecycle
class DashboardFragment : Fragment() {
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // Initialize views, managers, listeners
    }
    
    override fun onResume() {
        super.onResume()
        // Start/resume active operations (sensors, location)
    }
    
    override fun onPause() {
        super.onPause()
        // Stop/pause active operations
    }
}

// ❌ Wrong: Starting operations in onCreateView
override fun onCreateView(...): View? {
    sensorManager.registerListener(this, sensor) // ❌ Will drain battery
    return inflater.inflate(...)
}
```

#### Permission Handling

```kotlin
// ✅ Correct: Check before using
if (ContextCompat.checkSelfPermission(
    context, 
    Manifest.permission.ACCESS_FINE_LOCATION
) == PackageManager.PERMISSION_GRANTED) {
    startLocationUpdates()
}

// ❌ Wrong: Assume permission granted
fusedLocationClient.requestLocationUpdates(locationRequest, ...)
```

#### Resource Management

```kotlin
// ✅ Correct: Unregister listeners
override fun onPause() {
    super.onPause()
    sensorManager.unregisterListener(this)  // Stop listening
    fusedLocationClient.removeLocationUpdates(locationCallback)  // Stop updates
}

// ❌ Wrong: Forget to unregister
override fun onPause() {
    super.onPause()
    // Listeners keep running, draining battery!
}
```

### Git Workflow

```bash
# Clone or update repo
cd d:\code\andriod_tool\SimpleButtonApp
git status

# Create feature branch
git checkout -b feature/new-sensor-display

# Make changes and test
# ...

# Commit with clear message
git add .
git commit -m "feat: Add magnetometer display to Dashboard"

# Push to remote
git push origin feature/new-sensor-display

# Create Pull Request (GitHub)
# - Add description
# - Ensure tests pass
# - Request review
```

### Version Management

Version follows **Semantic Versioning**: `MAJOR.MINOR.PATCH`

```gradle
// In app/build.gradle
versionCode = 1        // Internal: increments for every release
versionName = "1.0"    // User-visible: Major.Minor.Patch

// For next release:
versionCode = 2
versionName = "1.1"    // Bug fix: increment PATCH
// or
versionName = "2.0"    // Breaking change: increment MAJOR
```

### ProGuard Minification

Release builds use ProGuard to reduce APK size:

- App code: Minified (names shortened)
- AndroidX: Preserved (stable API)
- Google Play Services: Preserved
- Native methods: Preserved
- Debug logging: Removed

**Custom Rules** in `proguard-rules.pro`:

```
-keep class com.example.simplebuttonapp.** { *; }  # Preserve app classes
-keepclassmembers class * {
    native <methods>;
}  # Preserve JNI methods
```

---

## Configuration Reference

### Build Configuration Files

#### `build.gradle` (Root)

```gradle
buildscript {
    ext.kotlin_version = "1.9.0"

    repositories {
        google()         # Android libraries
        mavenCentral()   # Third-party libraries
    }

    dependencies {
        classpath "com.android.tools.build:gradle:8.1.0"
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }  # GitHub releases (usb-serial-for-android)
    }
}
```

**Purpose**: Defines build plugins and repositories for all modules.

#### `app/build.gradle`

```gradle
plugins {
    id 'com.android.application'  # Android app plugin
    id 'kotlin-android'           # Kotlin support
}

android {
    namespace 'com.example.simplebuttonapp'
    compileSdk 33                 # Build against Android 13
    
    defaultConfig {
        applicationId "com.example.simplebuttonapp"
        minSdk 26                 # Support Android 8.0+
        targetSdk 33              # Optimized for Android 13
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled true    # Enable ProGuard
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    lint {
        checkReleaseBuilds true   # Strict lint checks
        warningsAsErrors true     # Fail on warnings
    }
}

dependencies {
    // Kotlin runtime
    implementation "org.jetbrains.kotlin:kotlin-stdlib:1.9.0"

    // AndroidX core
    implementation "androidx.appcompat:appcompat:1.6.0"
    implementation "androidx.core:core-ktx:1.10.1"
    
    // Location/GPS
    implementation "com.google.android.gms:play-services-location:21.0.1"
    
    // UI components
    implementation "com.google.android.material:material:1.9.0"
    
    // Fragment navigation
    implementation "androidx.fragment:fragment-ktx:1.6.1"

    // MQTT connectivity
    implementation "org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.2.5"

    // USB serial
    implementation "com.github.mik3y:usb-serial-for-android:3.10.0"

    // Testing
    testImplementation "junit:junit:4.13.2"
    androidTestImplementation "androidx.test.ext:junit:1.1.5"
    androidTestImplementation "androidx.test.espresso:espresso-core:3.5.1"
}
```

**Purpose**: Defines app build configuration, SDK targets, dependencies.

#### `gradle.properties`

```properties
# JVM memory for Gradle daemon
org.gradle.jvmargs=-Xmx2048m

# Performance: use parallel builds and caching
org.gradle.parallel=true
org.gradle.caching=true

# AndroidX support
android.useAndroidX=true
android.enableJetifier=true

# Suppress compile SDK warnings
android.suppressUnsupportedCompileSdk=34

# Kotlin code style (official style guide)
kotlin.code.style=official
```

#### `settings.gradle`

```gradle
rootProject.name = "SimpleButtonApp"
include ':app'
```

**Purpose**: Declares modules included in build.

#### `AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Required permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <!-- Optional: USB host feature -->
    <uses-feature
        android:name="android.hardware.usb.host"
        android:required="false" />

    <application
        android:label="SimpleButtonApp"
        android:theme="@style/Theme.AppCompat.Light"
        android:networkSecurityConfig="@xml/network_security_config">

        <!-- Main activity -->
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>

</manifest>
```

**Permissions Explained**:
- `INTERNET`: Required for MQTT broker connectivity
- `ACCESS_FINE_LOCATION`: High-accuracy GPS (required for DashboardFragment & DevicesFragment)
- `ACCESS_COARSE_LOCATION`: Network-based location (backup if GPS unavailable)

#### `network_security_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="false">10.3.3.31</domain>
    </domain-config>
</network-security-config>
```

**Purpose**: Allows cleartext (non-HTTPS) HTTP to `10.3.3.31` for Settings WebView.

#### `proguard-rules.pro`

```
# Keep Android framework classes
-keep class android.** { *; }
-keep interface android.** { *; }

# Keep AndroidX libraries
-keep class androidx.** { *; }
-keep interface androidx.** { *; }

# Keep Google Play Services
-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**

# Keep app package
-keep class com.example.simplebuttonapp.** { *; }

# Remove debug logging in release
-assumenosideeffects class android.util.Log {
    public static *** d(...);
    public static *** v(...);
}

# Keep native methods
-keepclasseswithmembernames class * {
    native <methods>;
}

# Keep enums
-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}

# Keep Kotlin metadata
-keep class kotlin.** { *; }
```

### Android Manifest Permissions Deep Dive

#### Location Permissions (Runtime)

API 23+ requires runtime permission requests:

```kotlin
// Check if permission granted
val fineLocationGranted = ContextCompat.checkSelfPermission(
    context,
    Manifest.permission.ACCESS_FINE_LOCATION
) == PackageManager.PERMISSION_GRANTED

// If not granted, request
if (!fineLocationGranted) {
    ActivityCompat.requestPermissions(
        activity,
        arrayOf(
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.ACCESS_COARSE_LOCATION
        ),
        REQUEST_LOCATION_PERMISSION_CODE
    )
}

// Handle result
override fun onRequestPermissionsResult(
    requestCode: Int,
    permissions: Array<String>,
    grantResults: IntArray
) {
    when (requestCode) {
        REQUEST_LOCATION_PERMISSION_CODE -> {
            if (grantResults.isNotEmpty() && 
                grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                // Permission granted, proceed
                startLocationUpdates()
            }
        }
    }
}
```

#### Internet Permission (Implicit)

- Declared in manifest
- No runtime check required
- Automatically granted at install time

### Resource Configuration

#### String Resources (`strings.xml`)

```xml
<!-- Sensor titles and labels -->
<string name="accelerometer_title">Accelerometer (m/s²)</string>
<string name="sensor_value_format" formatted="false">%s: %.3f</string>

<!-- GPS labels and formats -->
<string name="latitude_format">%.6f°</string>
<string name="gps_found">GPS Location Found ✓</string>

<!-- MQTT UI labels -->
<string name="mqtt_title">MQTT GPS Publisher</string>
```

#### Color Resources (`colors.xml`)

```xml
<!-- Status indicators -->
<color name="status_blue">#2196F3</color>
<color name="status_green">#4CAF50</color>
<color name="status_red">#F44336</color>
```

---

## Troubleshooting Common Setup Issues

### Issue 1: "JAVA_HOME not recognized"

**Symptom**: `'java' is not recognized as an internal or external command`

**Solution**:
```powershell
# Verify JAVA_HOME
echo $env:JAVA_HOME

# If empty, set it (PowerShell as Admin):
[Environment]::SetEnvironmentVariable("JAVA_HOME", "d:\code\andriod_tool\jdk-17.0.10+7", "User")

# Add to PATH:
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
$newPath = "$currentPath;d:\code\andriod_tool\jdk-17.0.10+7\bin"
[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")

# Restart terminal and verify:
java -version
```

### Issue 2: "Gradle not found"

**Symptom**: `'gradle' is not recognized`

**Solution**:
```powershell
# Use wrapper from project
cd d:\code\andriod_tool\SimpleButtonApp
.\gradlew assembleDebug    # Use wrapper, not gradle

# Or add Gradle to PATH:
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
$newPath = "$currentPath;d:\code\andriod_tool\gradle\bin"
[Environment]::SetEnvironmentVariable("PATH", $newPath, "User")

# Verify:
gradle --version
```

### Issue 3: "ANDROID_HOME not recognized"

**Symptom**: `Could not find android.jar`, or `ANDROID_HOME is not set`

**Solution**:
```powershell
# Check current value
echo $env:ANDROID_HOME

# If using Android Studio SDK:
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "C:\Users\<YourUsername>\AppData\Local\Android\Sdk", "User")

# If using workspace tools only:
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "d:\code\andriod_tool", "User")

# Verify:
adb version
```

### Issue 4: "No device found" when running `adb devices`

**Symptom**: `List of attached devices` (empty)

**Solutions**:

**For Physical Device**:
1. Enable USB Debugging:
   - Go to **Settings → Developer Options → USB Debugging**
   - If Developer Options hidden: **Settings → About Phone → Build Number** (tap 7 times)

2. Check USB connection:
   - Try different USB cable
   - Try different USB port
   - Unplug and replug device

3. Update adb:
   ```powershell
   adb kill-server
   adb start-server
   adb devices
   ```

4. Install ADB drivers (Windows):
   - Download from: https://developer.android.com/studio/run/win-usb
   - Run installer

**For Emulator**:
```powershell
# List running emulators
emulator -list-avds

# Start emulator if not running
emulator -avd TestDevice

# Wait 30 seconds for boot, then:
adb devices
```

### Issue 5: "Compilation failed: Cannot find symbol"

**Symptom**: Build error with unknown class/method

**Solution**:
```bash
# Clean rebuild
cd d:\code\andriod_tool\SimpleButtonApp
.\gradlew clean
.\gradlew build

# If still fails, check:
# - Import statements correct in .kt files
# - Resource IDs exist in XML (R.id.xxx)
# - Dependency versions in build.gradle
```

### Issue 6: "Gradle sync failed"

**Symptom**: Android Studio shows "Gradle sync failed"

**Solution**:
```bash
# 1. Clean Gradle cache
cd d:\code\andriod_tool\SimpleButtonApp
.\gradlew --stop

# 2. Delete local Gradle files
rmdir .gradle -Force -Recurse
rmdir app\build -Force -Recurse

# 3. Invalidate IDE cache (if using Android Studio)
# File → Invalidate Caches... → Invalidate and Restart

# 4. Try sync again
.\gradlew build
```

### Issue 7: "Permission denied when installing APK"

**Symptom**: `adb install` returns `INSTALL_FAILED_PERMISSION_DENIED`

**Solution**:
```bash
# Uninstall old version first
adb uninstall com.example.simplebuttonapp

# Then install fresh
adb install app/build/outputs/apk/debug/app-debug.apk

# Or force reinstall
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Issue 8: "App crashes on startup"

**Symptom**: App starts then immediately closes

**Solution**:
```bash
# 1. Check logs
adb logcat | findstr "SimpleButtonApp"
# or
adb logcat | findstr "FATAL"

# 2. Look for exceptions and note line numbers

# 3. Common causes:
# - Missing permission check
# - Null reference in onViewCreated
# - Missing resource ID

# 4. Fix the issue, rebuild, and reinstall
.\gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Issue 9: "Cannot connect to MQTT broker"

**Symptom**: MQTT connection fails in DevicesFragment

**Cause**: Broker IP or port incorrect

**Solution**:
```
1. Verify broker is running and accessible:
   - Ping broker IP: ping 192.168.x.x
   - Check port: telnet broker-ip port

2. Check firewall allows traffic

3. Verify app has INTERNET permission in manifest

4. Check logs for detailed error:
   adb logcat | findstr "MQTT"
```

### Issue 10: "GPS not getting location"

**Symptom**: DashboardFragment shows "Searching for GPS signal..."

**Cause**: Permission not granted or GPS not ready

**Solution**:
```
1. Verify permission granted:
   Settings → Apps → SimpleButtonApp → Permissions → Location

2. Wait for GPS fix (20-60 seconds):
   - First fix takes longer
   - Move outdoors
   - Disable Airplane mode

3. Check on emulator:
   - emulator has fake location support
   - Configure in Android Studio → Device Manager

4. Check logs:
   adb logcat | findstr "Location"
```

---

## Reusable Project Template

### About `app_template/`

The `app_template/` directory is a **blank Kotlin Android project** with:
- Same build configuration as SimpleButtonApp
- Same dependencies (ready to extend)
- Same project structure
- Ready to customize for new projects

### Creating a New Project from Template

```bash
# 1. Copy template
Copy-Item d:\code\andriod_tool\app_template d:\code\andriod_tool\MyNewApp -Recurse

# 2. Update project name
cd d:\code\andriod_tool\MyNewApp

# 3. Edit settings.gradle
# Change: rootProject.name = "SimpleButtonApp"
# To:     rootProject.name = "MyNewApp"

# 4. Edit gradle.properties (if desired)

# 5. Edit app/build.gradle namespace and applicationId
# namespace 'com.example.mynewapp'
# applicationId "com.example.mynewapp"

# 6. Rename package in Kotlin source
# com.example.simplebuttonapp → com.example.mynewapp

# 7. Rename AndroidManifest activities
# com.example.simplebuttonapp → com.example.mynewapp

# 8. Test build
cd d:\code\andriod_tool\MyNewApp
.\gradlew build
```

### Template Customization Guide

#### Step 1: Update Project Metadata

**`settings.gradle`**:
```gradle
rootProject.name = "MyProjectName"
include ':app'
```

#### Step 2: Update App Namespace

**`app/build.gradle`**:
```gradle
android {
    namespace 'com.example.myproject'
    
    defaultConfig {
        applicationId "com.example.myproject"
        // ...
    }
}
```

#### Step 3: Update Package Name in Code

Rename the package directory:
```bash
# Old: app/src/main/kotlin/com/example/simplebuttonapp/
# New: app/src/main/kotlin/com/example/myproject/

# In Android Studio:
# Right-click package → Refactor → Rename
```

#### Step 4: Update AndroidManifest

**`app/src/main/AndroidManifest.xml`**:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:label="MyProjectName"
        ...
    >
        <activity
            android:name=".MainActivity"
            ...
        />
    </application>
</manifest>
```

#### Step 5: Update Resource Strings

**`app/src/main/res/values/strings.xml`**:
```xml
<resources>
    <string name="app_name">MyProjectName</string>
    <!-- Add your app strings -->
</resources>
```

#### Step 6: Build & Test

```bash
cd d:\code\andriod_tool\MyNewApp
.\gradlew build
```

### Template Dependency Reference

The template includes these production-ready dependencies:

```gradle
dependencies {
    // Kotlin
    implementation "org.jetbrains.kotlin:kotlin-stdlib:1.9.0"

    // AndroidX Core
    implementation "androidx.appcompat:appcompat:1.6.0"
    implementation "androidx.core:core-ktx:1.10.1"

    // Testing
    testImplementation "junit:junit:4.13.2"
    androidTestImplementation "androidx.test.ext:junit:1.1.5"
    androidTestImplementation "androidx.test.espresso:espresso-core:3.5.1"
}
```

Add additional dependencies as needed:

```gradle
// Example: Add networking
implementation "com.squareup.okhttp3:okhttp:4.11.0"

// Example: Add database
implementation "androidx.room:room-runtime:2.5.2"
annotationProcessor "androidx.room:room-compiler:2.5.2"

// Example: Add reactive
implementation "io.reactivex.rxjava3:rxjava:3.1.6"
```

---

## Validation Checklist

### Pre-Development Verification

Before starting development, verify complete setup:

- [ ] **Java Installation**
  ```powershell
  java -version
  # Output should be: java version "17.0.10"
  ```

- [ ] **Gradle Installation**
  ```powershell
  gradle --version
  # Output should be: Gradle 8.5 or later
  ```

- [ ] **Android SDK**
  ```powershell
  adb version
  # Output should show: Android Debug Bridge version
  ```

- [ ] **Device Connection**
  ```powershell
  adb devices
  # Output should list your device
  ```

- [ ] **Environment Variables**
  ```powershell
  echo $env:JAVA_HOME       # Should show JDK path
  echo $env:ANDROID_HOME    # Should show Android SDK path
  ```

- [ ] **Project Cloned**
  ```powershell
  cd d:\code\andriod_tool\SimpleButtonApp
  ls                        # Should show build.gradle, settings.gradle, etc.
  ```

### First Build Verification

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# 1. Clean build
.\gradlew clean

# 2. Build debug APK
.\gradlew assembleDebug

# Expected:
# - No errors in output
# - BUILD SUCCESSFUL message
# - APK created at: app/build/outputs/apk/debug/app-debug.apk

# 3. Verify APK exists
ls app/build/outputs/apk/debug/app-debug.apk

# 4. Check size (should be 3-5 MB)
(ls app/build/outputs/apk/debug/app-debug.apk).Length / 1MB
```

### Installation Verification

```bash
# 1. Install
adb install -r app/build/outputs/apk/debug/app-debug.apk
# Expected: Success

# 2. Launch
adb shell am start -n com.example.simplebuttonapp/.MainActivity
# Expected: No error

# 3. Verify app appears on device
# Check device home screen for SimpleButtonApp icon

# 4. Verify app runs
# Open app, check Dashboard shows sensor data
# Check if GPS location appears after 30 seconds
```

### Runtime Verification

**On Device/Emulator**:

1. **Sensor Data**
   - [ ] Dashboard tab shows accelerometer values (changes when device moves)
   - [ ] Dashboard tab shows gyroscope values
   - [ ] Dashboard tab shows magnetometer values

2. **GPS Data**
   - [ ] Dashboard tab shows "GPS Location Found" after 30-60 seconds (outdoor)
   - [ ] Latitude and longitude display
   - [ ] Accuracy shows (< 20m is good)

3. **MQTT (Optional)**
   - [ ] Devices tab loads without crashing
   - [ ] Can enter broker IP, port, device name
   - [ ] Topic preview updates when device name changes

4. **Settings (Optional)**
   - [ ] Settings tab loads WebView
   - [ ] WebView attempts to load http://10.3.3.31:5000

5. **About (Optional)**
   - [ ] About tab loads
   - [ ] USB devices can be scanned (if OTG adapter connected)

### Continuous Integration Checks

```bash
cd d:\code\andriod_tool\SimpleButtonApp

# 1. Check for errors
.\gradlew lint

# 2. Run tests
.\gradlew test

# 3. Check code style
.\gradlew ktlint  # if configured

# 4. Build release version
.\gradlew assembleRelease
```

---

## Appendix: Quick Reference

### Essential Commands

| Task | Command |
|------|---------|
| Build debug | `.\gradlew assembleDebug` |
| Build release | `.\gradlew assembleRelease` |
| Install | `adb install -r app/build/outputs/apk/debug/app-debug.apk` |
| Launch | `adb shell am start -n com.example.simplebuttonapp/.MainActivity` |
| View logs | `adb logcat` |
| Connect device | Connect via USB + enable developer mode |
| List devices | `adb devices` |
| Clean | `.\gradlew clean` |
| Run tests | `.\gradlew test` |

### File Structure Quick Reference

| Path | Purpose |
|------|---------|
| `build.gradle` | Root build config |
| `app/build.gradle` | App-level build config |
| `gradle.properties` | Gradle settings |
| `settings.gradle` | Module declarations |
| `app/src/main/AndroidManifest.xml` | App manifest |
| `app/src/main/kotlin/` | Kotlin source code |
| `app/src/main/res/` | UI resources (layouts, strings, colors) |
| `app/build/` | Generated artifacts (ignore) |

### Gradle Wrapper Usage

```bash
# The workspace includes Gradle wrapper (no need to install Gradle)
# Run from project directory:

cd d:\code\andriod_tool\SimpleButtonApp

# Windows:
.\gradlew assembleDebug

# macOS/Linux:
./gradlew assembleDebug
```

### Dependency Version Pinning

To update a dependency, edit `app/build.gradle`:

```gradle
dependencies {
    // OLD:
    implementation "androidx.appcompat:appcompat:1.6.0"
    
    // NEW:
    implementation "androidx.appcompat:appcompat:1.7.0"
}
```

Then rebuild:
```bash
.\gradlew build    # Downloads new version
```

### Android API Level Reference

| Level | Version | Code Name | Min Support |
|-------|---------|-----------|-------------|
| 26 | Android 8.0 | Oreo | Current minimum |
| 29 | Android 10 | Q | — |
| 33 | Android 13 | Tiramisu | Current target |
| 34 | Android 14 | UpsideDownCake | Available |

---

## Support & Additional Resources

### Official Documentation

- **Android Developers**: https://developer.android.com/
- **Kotlin Documentation**: https://kotlinlang.org/docs/
- **Gradle Documentation**: https://docs.gradle.org/
- **Android Gradle Plugin**: https://developer.android.com/studio/releases/gradle-plugin

### Key Dependencies Documentation

- **AndroidX**: https://developer.android.com/jetpack/androidx
- **Google Play Services**: https://developers.google.com/android/guides/overview
- **Material Design**: https://material.io/develop/android
- **Eclipse Paho MQTT**: https://www.eclipse.org/paho/
- **USB Serial for Android**: https://github.com/mik3y/usb-serial-for-android

### Common Issues & FAQs

See [Troubleshooting Common Setup Issues](#troubleshooting-common-setup-issues) above for solutions to the most common problems.

### Getting Help

1. **Check the included documentation**:
   - [CONFIGURATION.md](SimpleButtonApp/CONFIGURATION.md) - Build configuration details
   - [CODEBASE_OVERVIEW.md](SimpleButtonApp/CODEBASE_OVERVIEW.md) - Code architecture
   - [AGENT.md](SimpleButtonApp/AGENT.md) - Development guidelines
   - [SKILL.md](SimpleButtonApp/SKILL.md) - Development best practices

2. **Search existing issues**: GitHub Issues in project repository

3. **Consult official resources**: Android docs, Kotlin docs, Gradle docs (links above)

---

## Document Maintenance

| Date | Version | Changes |
|------|---------|---------|
| June 2026 | 1.0 | Initial comprehensive README |

---

**End of README**

*This document provides complete, production-ready guidance for setting up, building, running, and extending the SimpleButtonApp Android development project on Windows. Refer to included CONFIGURATION.md, CODEBASE_OVERVIEW.md, AGENT.md, and SKILL.md files for deeper technical details.*
