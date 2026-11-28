# Emulator & Simulator Command Line Guide

This guide covers all the essential terminal commands to manage, launch, and interact with **Android Emulators** and **iOS Simulators**.

---

## 📱 Android Emulator (AVD)

The Android `emulator` tool is located inside your Android SDK directory (typically `~/Library/Android/sdk/emulator` on macOS, `%LOCALAPPDATA%\Android\Sdk\emulator` on Windows, or `~/Android/Sdk/emulator` on Linux).

### 1. List Available Emulators
Before running an emulator, list all created Android Virtual Devices (AVDs) to get their exact names.
```bash
emulator -list-avds
```

### 2. Basic Launch Commands
Run an emulator using its AVD name (replace `<avd_name>` with the actual name, e.g., `Pixel_8_API_34`):
```bash
# Standard launch
emulator -avd <avd_name>

# Shorthand syntax
emulator @<avd_name>

# Run in the background (detached from terminal)
emulator -avd <avd_name> &
```

### 3. Boot & Performance Options
Control how the emulator starts up and utilizes system resources.
```bash
# Cold boot (ignore saved snapshot and boot from scratch)
emulator -avd <avd_name> -no-snapshot-load

# Do not save state on exit
emulator -avd <avd_name> -no-snapshot-save

# Disable snapshots completely (both load and save)
emulator -avd <avd_name> -no-snapshot

# Wipe all user data (factory reset the emulator)
emulator -avd <avd_name> -wipe-data

# Headless mode (run without GUI window - great for CI/CD)
emulator -avd <avd_name> -no-window

# Disable audio (prevents audio driver issues/lag)
emulator -avd <avd_name> -no-audio

# Disable boot animation for faster startup
emulator -avd <avd_name> -no-boot-anim
```

### 4. Hardware & Graphics Acceleration
```bash
# Set GPU acceleration mode (auto, host, swiftshader_indirect, off)
emulator -avd <avd_name> -gpu host

# Set custom RAM size (in MB)
emulator -avd <avd_name> -memory 4096

# Set number of CPU cores
emulator -avd <avd_name> -cores 4

# Set internal storage partition size
emulator -avd <avd_name> -partition-size 8192
```

### 5. Network & Proxy Configurations
```bash
# Configure HTTP proxy
emulator -avd <avd_name> -http-proxy http://127.0.0.1:8888

# Set custom DNS server
emulator -avd <avd_name> -dns-server 8.8.8.8

# Simulate network speed (gsm, hscsd, gprs, edge, umts, hsdpa, lte, evdo, full)
emulator -avd <avd_name> -netspeed edge

# Simulate network latency/delay (none, gprs, edge, umts)
emulator -avd <avd_name> -netdelay umts
```

### 6. Managing AVDs (`avdmanager` & `sdkmanager`)
Located in `cmdline-tools/latest/bin/`:
```bash
# List all installed system images and tools
sdkmanager --list

# Download a system image
sdkmanager "system-images;android-34;google_apis;x86_64"

# Create a new AVD
avdmanager create avd -n My_New_AVD -k "system-images;android-34;google_apis;x86_64" -d "pixel_7"

# Delete an AVD
avdmanager delete avd -n My_New_AVD
```

### 7. Controlling Running Emulators via ADB
Once an emulator is running, use Android Debug Bridge (`adb`) to interact with it:
```bash
# List all running emulators and connected devices
adb devices

# Shut down / kill a specific running emulator
adb -s emulator-5554 emu kill

# Install an APK onto the running emulator
adb -s emulator-5554 install path/to/app.apk

# Take a screenshot and save to local machine
adb -s emulator-5554 exec-out screencap -p > screen.png

# Record emulator screen
adb -s emulator-5554 shell screenrecord /sdcard/demo.mp4

# Simulate GPS location (longitude latitude)
adb -s emulator-5554 emu geo fix -122.084 37.422
```

---

## 🍎 iOS Simulator (macOS Only)

iOS Simulators are managed using Apple's `simctl` utility via `xcrun`.

### 1. List Available Simulators
```bash
# List all available device types, runtimes, and devices
xcrun simctl list

# List only available devices (with their UDIDs)
xcrun simctl list devices available
```

### 2. Boot & Open Simulator
```bash
# Boot a specific simulator using its UDID or exact Name
xcrun simctl boot "iPhone 15 Pro"
# OR using UDID
xcrun simctl boot <DEVICE_UDID>

# Open the Simulator GUI app
open -a Simulator

# Boot and open GUI in one command
xcrun simctl boot "iPhone 15 Pro" && open -a Simulator
```

### 3. Manage Simulator State & Apps
```bash
# Shut down a specific simulator
xcrun simctl shutdown "iPhone 15 Pro"

# Shut down all running simulators
xcrun simctl shutdown all

# Erase all content and settings (factory reset)
xcrun simctl erase "iPhone 15 Pro"

# Install an .app bundle on the booted simulator
xcrun simctl install booted path/to/YourApp.app

# Launch an installed app using its Bundle ID
xcrun simctl launch booted com.example.yourapp

# Take a screenshot
xcrun simctl io booted screenshot screenshot.png

# Record video
xcrun simctl io booted recordVideo video.mp4
```

---

## 🛠️ Flutter & React Native Shortcuts

If you are using cross-platform frameworks, you can also list and launch emulators directly through their CLIs:

### Flutter
```bash
# List all available Android & iOS emulators
flutter emulators

# Launch a specific emulator by ID
flutter emulators --launch <emulator_id>
```

### React Native / Expo
```bash
# Run React Native on a specific Android emulator
npx react-native run-android --deviceId=emulator-5554

# Run React Native on a specific iOS simulator
npx react-native run-ios --simulator="iPhone 15 Pro"
```
