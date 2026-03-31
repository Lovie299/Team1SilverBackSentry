# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.


## Project Overview

SilverBack Sentry is an offline-first mobile application designed for gorilla conservation rangers working in remote forest environments where traditional communication fails due to thick forest canopies and rugged terrain. The app allows rangers to log sightings, track gorilla locations, share observations in real-time, and communicate with team members—all while functioning seamlessly offline.

**Key Features:**
- Offline-first data collection with automatic sync
- Real-time group chat for team coordination
- Interactive gorilla tracking with location accuracy indicators
- Image capture with local storage management
- Hardware diagnostics for device monitoring
- Network state management for connectivity detection

## Why You Need an Expo Project ID

Expo requires a `projectId` to send push notifications because it needs to know which app the notification belongs to . This ID is created when you set up your project with Expo Application Services (EAS).

## Step-by-Step Setup Guide

### Step 1: Create an Expo Account (if you don't have one)

1. Go to [expo.dev/signup](https://expo.dev/signup)
2. Sign up using GitHub or Google (easiest)
3. Note your username

### Step 2: Install EAS CLI

Open your terminal in your project directory and run:

```bash
npm install -g eas-cli
```

### Step 3: Login to Expo

```bash
eas login
```

This will open a browser window for you to authenticate. After logging in, you'll see confirmation in your terminal.

### Step 4: Configure EAS for Your Project

Run this command in your project root:

```bash
eas build:configure
```

This command will:
- Check your project configuration
- Create or update `eas.json` file
- Register your project on Expo's servers
- Generate a unique **Project ID** for your app 

### Step 5: Find Your Project ID

After running the configuration, your Project ID will be automatically added to your `app.json`. Open `app.json` and look for:

```json
{
  "expo": {
    "extra": {
      "eas": {
        "projectId": "6871505d-550b-4d0e-8e87-b6537f15a5b4"
      }
    }
  }
}
```

The long string of letters and numbers is your Project ID. It should look something like `6871505d-550b-4d0e-8e87-b6537f15a5b4` .

### Step 6: Update Your `app.json` (if needed)

If the Project ID wasn't automatically added, manually add it to your `app.json`:

```json
{
  "expo": {
    "name": "SilverBackSentry",
    "slug": "SilverBackSentry",
    // ... other configurations
    "extra": {
      "eas": {
        "projectId": "YOUR_PROJECT_ID_HERE"
      }
    }
  }
}
```

### Step 7: Test Push Notifications

Now that you have your Project ID, push notifications should work. However, **important note**: Push notifications won't work in Expo Go! You need to build a development client or production app.

#### Option A: Build a Development Client (Recommended for Testing)

```bash
eas build --platform android --profile development
# or for iOS
eas build --platform ios --profile development
```

After the build completes, download and install the app on your physical device.

#### Option B: Build a Preview APK

```bash
eas build --platform android --profile preview
```

This creates an APK you can install directly on Android devices .

### Step 8: Run Your App with the Development Client

After installing the development client:

```bash
npx expo start --dev-client
```

Then open the app on your device. Push notifications should now work!

## Important Notes

### Push Notifications Won't Work in Expo Go

This is a critical point: **Expo Go does not support push notifications** . You must use a development build or production build to test notifications.

### For iOS Notifications

If you're testing on iOS, you'll need to:
1. Have an Apple Developer account
2. Configure Apple Push Notification service (APNs)
3. Upload your APNs key to Expo

### Your Current Code Already Has the Right Setup

Your `ChatScreen` already has the code to get the Project ID from `app.json`:

```javascript
const projectId = Constants.expoConfig?.extra?.eas?.projectId;
```

So once you add the Project ID to `app.json`, it will work automatically.

## Quick Troubleshooting

If notifications still aren't working:

1. **Check your `app.json`** - Make sure the Project ID is correctly added
2. **Rebuild your app** - Changes to `app.json` require a rebuild
3. **Check device permissions** - Make sure notifications are enabled for your app
4. **Check console logs** - Look for "Expo push token:" in your logs to confirm token generation

## Summary of What You Need

1. ✅ Expo account
2. ✅ EAS CLI installed
3. ✅ Run `eas build:configure` to get Project ID
4. ✅ Project ID added to `app.json`
5. ✅ Build the app (not Expo Go)
6. ✅ Run with `--dev-client` flag


<!-- Natukunda Jovita Implementation -->
### ============= Qn1 Implementation ==================================================
![alt text](image.png) --> Qn 1 SilverBackSentry Implementation
Created a database folder with 
    --> DatabaseService.js 🫱🏽 Creating a Room Database Schema with SQLite.
    --> ObservationDao.js 🫱🏽 A Data Access Object for type-safe operations.
    --> TypeConverter.js 🫱🏽 For complex types.
    --> MigrationTester.js 🫱🏽 Migration Testing Utility

    🧐 Added a database_test.jsx file to create a temporary screen and test if the database is working.
    --> Made adjustments to _layout.jsx - Adding a test screen to my naviagtion.
    --> Adjustments to index.jsx - Simple console test log.

============================================================================
Key Achievements
============================================================================
Requirement	Status	Evidence
Room Database Schema	✅ Working	Tables created successfully
CRUD Operations	✅ Working	Insert, Read, Delete tested
Safe Migrations	✅ Working	Version 0→1→2 completed
No Data Loss	✅ Verified	Test data cleaned up properly
Offline Storage	✅ Working	SQLite database initialized
Firestore Sync	✅ Still Working	24 observations received

#### =========== Q7 Implementation =================================================
![alt text](image-1.png)  
1. New File: database/ObservationRepository.js
    -->Created a complete repository class that:
    -->Manages all data operations through a single interface
    -->Enforces Room as the Single Source of Truth
    -->Handles real-time Firestore sync
    -->Manages UI subscriptions for automatic updates
    -->Implements network-aware auto-sync

2. Updated File: app/contexts/ObservationContext.jsx
    -->Created a hybrid version that:
    -->Preserves ALL existing functionality (no breaking changes)
    -->Adds optional repository methods for testing
    -->Allows gradual migration without risk
    -->Maintains backward compatibility

3. Added Repository Test in app/index.jsx
    -->Added a non-blocking test that:
    -->Verifies repository initialization
    -->Confirms Room database connection
    -->Displays observation counts
    -->Runs silently without affecting app performance

===============================================================
Hard Location (GPS Fusion) - Enhanced Location Accuracy
===============================================================
#### 📍 Purpose
Gorilla tracking requires precise location data, but GPS signals are notoriously unreliable under dense forest canopies. This implementation combines multiple location providers to deliver the most accurate coordinates possible when rangers log a sighting, ensuring that conservation teams can reliably locate and track gorilla groups.

#### 🔧 Technical Approach
- **Fused Location Provider:** Uses `expo-location` with `Location.Accuracy.Balanced` (equivalent to Android's `PRIORITY_BALANCED_POWER_ACCURACY`), which balances power consumption with location accuracy
- **Fallback Mechanism:** Implements `getLastKnownPositionAsync()` as a fallback when GPS signal is weak or unavailable
- **Accuracy Comparison:** Compares accuracy radii between current and last known locations, automatically selecting the most accurate source
- **Confidence Indicator:** Displays a real-time accuracy meter showing both the margin of error (in meters) and the location source (GPS or Last Known)

#### 📂 Implementation Location
**File:** `app/tracking/index.jsx`
**Key Function:** `useEffect` location initialization (lines 80-120)

===============================================================
Connectivity Background Sync - Automatic Offline-Online Sync
===============================================================
🌐 Purpose
Rangers work in areas with intermittent connectivity. This implementation ensures that no data is lost when offline, and automatically synchronizes all observations when a connection is restored—without requiring manual intervention or battery-draining polling.

🔧 Technical Approach
-->Event-Driven Sync: Uses NetInfo.addEventListener() to detect network state changes (no polling, battery efficient)
-->Automatic Upload: When device transitions from offline to online, syncNow() is triggered automatically
-->Offline Queue: Unsynced observations are stored locally in AsyncStorage with a synced: false flag
-->Background Task: Optional background fetch registered for Android (runs every 15 minutes) to sync even when app is closed

📂 Implementation Location
Main Sync Logic: app/contexts/ObservationContext.jsx - syncNow() function
Network Listener: app/contexts/ObservationContext.jsx - useEffect watching NetInfo
Background Sync: app/backgroundSync.js (Android only)

✅ How to Test
-->Open the Tracking (Map) tab
-->Locate the accuracy badge at the top of the screen
-->Observe the accuracy reading (e.g., "Accuracy: 15m • GPS")
-->In areas with poor GPS signal, the system will fall back to last known location
-->The badge will update to show the source as "Last Known"

✅ How to Test
-->Turn off Wi-Fi/Data on your device
-->Add a new gorilla sighting (it will show a "Pending Sync" orange badge)
-->Turn on Wi-Fi/Data
-->The observation will automatically sync and change to a "Synced" green badge
-->Pull down to refresh the list to manually trigger sync at any time
-->Check the home screen for sync status indicators

============================================================
Offline Image Capture - Local Storage & Storage Management
============================================================
📸 Purpose
Rangers need to document gorillas with photographs even when offline. This implementation allows multiple photos per sighting, stores them locally on the device, and actively manages storage space to prevent the device from filling up during long expeditions in the field.

🔧 Technical Approach
-->Local Image Storage: Photos are saved to the app's document directory using expo-file-system
-->Multiple Photos Support: Rangers can take multiple photos per sighting, all stored locally as URIs
-->Storage Space Monitoring: Uses getFreeDiskStorageAsync() to check available space and warns when below 50MB
-->Image Gallery Preview: Horizontal scrollable gallery showing all captured photos with ability to remove individual images
-->Offline-First Design: No cloud storage required—images remain on device, eliminating data costs and ensuring offline access

📂 Implementation Location
-->Camera Function: app/tracking/index.jsx - takePhoto() function
-->Storage Check: app/utils/storageHelper.js - checkFreeSpace() function
-->Image Gallery UI: Tracking screen modal showing photo previews

✅ How to Test
-->Open the Tracking (Map) tab
-->Tap the green + button to add a new sighting
-->Fill in gorilla details and tap "Take Photo"
-->Take a photo—it will appear in the gallery below
-->Take multiple photos to test the gallery
-->Tap the X button on any photo to remove it
-->Save the observation—all photos are stored locally on the device
-->Low storage warning appears automatically when space is low
