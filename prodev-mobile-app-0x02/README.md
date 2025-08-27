# Mobile Development with React Native

## Implementing Safe Areas, Images, and Touchable Components in React Native

### Objectives

This project explores essential React Native components like SafeAreaView, Image, ImageBackground, TouchableOpacity, and Dimensions. These components are crucial for building visually appealing and responsive applications.

### Instructions

#### 📦 Installation & Setup

```bash
npx create-expo-app@latest prodev-mobile-app-0x02

cd prodev-mobile-app-0x02

npm run reset-project
```

#### 🖼️ UI Overview

- **Safe Area Support**: Wrapped **app/index.tsx** with `SafeAreaProvider` and `SafeAreaView` to avoid overlap with device notches.
- **Full-Screen Background**: `ImageBackground` with `resizeMode="cover"` and `Dimensions.get("window").height` ensures full coverage.
- **Logo Display**: Centered company logo inside a styled `View`.

#### ✨ Features

- Safe areas and responsive layout
- Branded logo placement
- Introductory headline & description
- Styled action buttons with `TouchableOpacity`
- Background image covering the full screen
