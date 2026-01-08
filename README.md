# Sparkle.Ai - React Native App

A beautiful React Native app built with Expo, featuring a modern home page UI.

## Features

- 🎨 Modern and clean UI design
- 📱 Responsive layout for mobile devices
- ⚡ Fast and smooth performance
- 🔄 Easy to view on your phone using Expo Go

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo Go app on your phone (iOS or Android)

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the Expo development server:
```bash
npm start
```

### Viewing on Your Phone

#### Option 1: Using Expo Go App (Recommended)

1. **Install Expo Go** on your phone:
   - iOS: Download from [App Store](https://apps.apple.com/app/expo-go/id982107779)
   - Android: Download from [Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent)

2. **Start the development server**:
   ```bash
   npm start
   ```

3. **Connect to the app**:
   - **iOS**: Open the Camera app and scan the QR code shown in the terminal
   - **Android**: Open the Expo Go app and scan the QR code, or use the "Scan QR Code" option

4. Make sure your phone and computer are on the same Wi-Fi network

#### Option 2: Using Tunnel (If on different networks)

If your phone and computer are on different networks, you can use Expo's tunnel:

```bash
npm start -- --tunnel
```

Then scan the QR code with Expo Go.

### Development

- `npm start` - Start the Expo development server
- `npm run android` - Start on Android emulator
- `npm run ios` - Start on iOS simulator (macOS only)
- `npm run web` - Start in web browser

## Project Structure

```
Sparkle.Ai/
├── App.js                 # Main app entry point
├── src/
│   └── screens/
│       └── HomePage.js    # Home page component
├── package.json
├── app.json
└── babel.config.js
```

## Technologies Used

- React Native
- Expo
- React Native Safe Area Context
- React Native Screens

## License

MIT

