## Create Your First Mobile App

Set up your first mobile application using the Expo Router template. Document the scaffolding process and understand the file structure of a React Native application using Expo.

### Instructions

#### 1. Navigate to Your Project Directory

```bash
cd prodev-mobile-setup
```

#### 2. Set Up Your Project

```bash
npx create-expo-app@latest prodev-mobile-app-0x00
```

#### 3. Modify the Home Screen

- Open app/(tabs)/index.tsx.

- Locate the default text Welcome!.

- Change it to:
  **First App Created**

#### 4. Run and Test Your Application

Start the Expo development server:

```bash
npx expo start
```

#### 5. Reset the Application

Run the reset command and observe its effects:

```bash
npm run reset-project
```

#### Observations

- Expo automatically **moved the default template** into a new folder called **/app-example**.

- A minimal blank template was left in the root project directory to serve as a fresh starting point.

- **/app-example** was added to .gitignore automatically

- The app broke and now using root **index.tsx** as the main page

- This allows me to reference the original Expo starter structure inside app-example/, while continuing development in the cleaned root project.
