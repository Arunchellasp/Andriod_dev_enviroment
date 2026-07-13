# Android Build And Debug Info

This workspace contains a local Android build environment and an Android app project named `SimpleButtonApp`.

## 1. How To Build

Open PowerShell in:

```powershell
D:\code\andriod_tool\SimpleButtonApp
```

Set the local JDK and Android SDK paths:

```powershell
$env:JAVA_HOME='D:\code\andriod_tool\jdk-17.0.10+7'
$env:ANDROID_HOME='D:\code\andriod_tool'
$env:ANDROID_SDK_ROOT='D:\code\andriod_tool'
```

Build the debug APK:

```powershell
D:\code\andriod_tool\gradle\bin\gradle.bat assembleDebug
```

The debug APK is created here:

```text
D:\code\andriod_tool\SimpleButtonApp\app\build\outputs\apk\debug\app-debug.apk
```

## 2. Identify Device, Install, Run, And Debug

List connected Android devices:

```powershell
adb devices -l
```

Example connected device from this environment:

```text
001956547003155 device product:GalagaIND model:A001 device:Galaga
```

Useful device identity commands:

```powershell
adb -s 001956547003155 shell getprop ro.product.manufacturer
adb -s 001956547003155 shell getprop ro.product.brand
adb -s 001956547003155 shell getprop ro.product.model
adb -s 001956547003155 shell getprop ro.product.device
adb -s 001956547003155 shell getprop ro.product.name
adb -s 001956547003155 shell getprop ro.build.version.release
adb -s 001956547003155 shell getprop ro.build.version.sdk
adb -s 001956547003155 shell getprop ro.build.display.id
```

Install the APK on the connected device:

```powershell
adb -s 001956547003155 install -r D:\code\andriod_tool\SimpleButtonApp\app\build\outputs\apk\debug\app-debug.apk
```

Run the app:

```powershell
adb -s 001956547003155 shell am start -n com.example.simplebuttonapp/.MainActivity
```

Check that the package is installed:

```powershell
adb -s 001956547003155 shell pm path com.example.simplebuttonapp
```

Find the launchable activity:

```powershell
adb -s 001956547003155 shell cmd package resolve-activity --brief com.example.simplebuttonapp
```

Clear logcat, launch the app, then read recent logs:

```powershell
adb -s 001956547003155 logcat -c
adb -s 001956547003155 shell am start -n com.example.simplebuttonapp/.MainActivity
adb -s 001956547003155 logcat -d -t 300 -v time
```

Show the current foreground activity:

```powershell
adb -s 001956547003155 shell dumpsys activity activities
```

Take a screenshot from the phone:

```powershell
adb -s 001956547003155 shell screencap -p /sdcard/screen-current.png
adb -s 001956547003155 pull /sdcard/screen-current.png D:\code\andriod_tool\SimpleButtonApp\screen-current.png
```

Uninstall the app:

```powershell
adb -s 001956547003155 uninstall com.example.simplebuttonapp
```

## 3. How To Set Up This Kind Of Android Build Environment

Install or prepare these tools:

1. JDK 17
2. Android SDK command line tools
3. Android SDK platform tools, including `adb`
4. Android SDK build tools
5. Android SDK platforms, such as `platforms\android-33`
6. Gradle

A simple local folder layout can look like this:

```text
D:\code\andriod_tool
  build-tools\
  cmdline-tools\
  gradle\
  jdk-17.0.10+7\
  licenses\
  platform-tools\
  platforms\
  SimpleButtonApp\
```

For every PowerShell session, set:

```powershell
$env:JAVA_HOME='D:\code\andriod_tool\jdk-17.0.10+7'
$env:ANDROID_HOME='D:\code\andriod_tool'
$env:ANDROID_SDK_ROOT='D:\code\andriod_tool'
$env:PATH='D:\code\andriod_tool\platform-tools;' + $env:PATH
```

Then verify:

```powershell
java -version
adb version
D:\code\andriod_tool\gradle\bin\gradle.bat --version
```

On the Android phone:

1. Enable Developer options.
2. Enable USB debugging.
3. Connect the phone using USB.
4. Accept the USB debugging authorization prompt on the phone.
5. Run `adb devices -l` and check that the device state is `device`.

If the device shows `unauthorized`, unlock the phone and accept the debugging prompt.

If no device appears, try a different USB cable, a different USB port, or reinstall the Android USB driver.

## 4. Current Environment Implementation

Workspace root:

```text
D:\code\andriod_tool
```

Android app project:

```text
D:\code\andriod_tool\SimpleButtonApp
```

Local JDK:

```text
D:\code\andriod_tool\jdk-17.0.10+7
```

Local Gradle executable:

```text
D:\code\andriod_tool\gradle\bin\gradle.bat
```

Android SDK root:

```text
D:\code\andriod_tool
```

ADB is available from:

```text
D:\code\andriod_tool\platform-tools
```

The app Gradle module is:

```text
D:\code\andriod_tool\SimpleButtonApp\app
```

Important Gradle configuration:

```text
Android Gradle Plugin: 8.1.0
Kotlin: 1.9.0
compileSdk: 33
minSdk: 26
targetSdk: 33
applicationId: com.example.simplebuttonapp
versionName: 1.0
```

Installed app package:

```text
com.example.simplebuttonapp
```

Main launcher activity:

```text
com.example.simplebuttonapp/.MainActivity
```

Current connected device:

```text
Serial: 001956547003155
Manufacturer: Nothing
Brand: Nothing
Model: A001
Device codename: Galaga
Product: GalagaIND
Android version: 16
SDK version: 36
Build: B4.1-260615-1653
```

The app was successfully built with:

```powershell
D:\code\andriod_tool\gradle\bin\gradle.bat assembleDebug
```

The app was successfully installed with:

```powershell
adb -s 001956547003155 install -r D:\code\andriod_tool\SimpleButtonApp\app\build\outputs\apk\debug\app-debug.apk
```

The app was successfully launched with:

```powershell
adb -s 001956547003155 shell am start -n com.example.simplebuttonapp/.MainActivity
```

The device screenshot confirmed that the app opens and displays sensor and GPS data.

