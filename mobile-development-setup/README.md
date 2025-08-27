# Mobile Development with React Native using Expo Framework

## Setting Up and Testing My Mobile Development Environment

### Objective

Mobile development demands more computational resources compared to web development. To ensure a smooth development experience, I am using the Expo Framework for React Native, which simplifies mobile app development and testing.

The goal of this setup is to prepare my system for building, testing, and running React Native apps efficiently across devices.

### Installed Tools Checklist

- ✅ Node.js LTS – Installed and verified
- ✅ VS Code – My IDE for development
- ✅ Expo CLI - Installed and verified (npm install -g expo-cli)
- ✅ macOS – Running as the host OS
- ✅ Expo Go (iOS) – Installed from the Apple App Store, signed up, and ready to scan and run projects

### Why Expo Go?

Unlike web development, mobile development relies on physical devices and emulators to test applications. Maintaining up-to-date emulators for the constantly evolving mobile ecosystem (e.g., iPhone 7 → iPhone 16 Pro Max, multiple Android models) can be expensive and resource-heavy.

Expo Go solves this problem by letting me:

- Run React Native projects directly on my physical device
- Avoid heavy emulator installations for iOS
- Save costs on testing across multiple device types

### Steps Taken to Install Expo Go (iOS)

1. Downloaded Expo Go from the Apple App Store
2. Opened the app and signed up with a new account.
3. Verified that the app is ready to scan QR codes for testing.

### Challenges

**✅ iOS**

I can already test my React Native apps on my iPhone using Expo Go. When I run npx expo start on my Mac, I’ll scan the QR code in Expo Go to launch the app.

**⚠️ Android Setup (Pending)**

Since I’m on macOS, I still need to:

1. Install **Android Studio** from the official **website: https://developer.android.com/studio**

2. Set up the **Android SDK** and configure environment variables (ANDROID_HOME, PATH).

3. Create and run an **Android Emulator**.

4. (Optional) Install **Expo Go APK manually** in the emulator for testing.

**Challenge**: Android Studio is a heavy installation and requires careful setup (correct version, SDK installation, and emulator configuration). This is more complex compared to the iOS Expo Go process.

### Progress Tracking

- [x] Installed Node.js LTS

- [x] Installed VS Code

- [x] Installed Expo Go on iPhone and signed in

- [] Install Android Studio

- [] Configure Android Emulator

- [] Run Expo projects on both iOS and Android devices

---

📌 With this setup, I’m now ready to start React Native development using Expo. iOS testing is already functional on my iPhone, while Android setup is pending completion.
