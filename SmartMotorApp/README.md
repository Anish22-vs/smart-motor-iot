# Smart Motor Expo dashboard

The app subscribes to live readings and history in Firebase Realtime Database. Its Dashboard, Controls, History and Settings tabs show motor status, send commands and support English, Telugu and Hindi.

## Run locally

```sh
cd SmartMotorApp
npm ci
npm run web
```

For a mobile development session, run `npm start` and follow the Expo prompts.

Set your Firebase project's client configuration in [src/firebase.js](src/firebase.js) for a live setup. The app expects telemetry at `motor/telemetry`, history at `motor/history` and control commands at `motor/commands`. A compatible device integration must write readings and apply commands. The [bundled Arduino sketch](../esp32-firmware/) uses Blynk.
