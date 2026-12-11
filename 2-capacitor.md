# Capacitor

## What is it
- Open-source tool by Ionic that turns a **web app (HTML, CSS, JS)** into a **native Android and iOS app**.
- One codebase: web + Android + iOS.
- Works with any framework: React, Vue, Angular, or plain JS.
- Your app runs inside a native **WebView**. Plugins give access to native features (camera, GPS, files, push notifications).

## How it works
```
Your web app (build output)  ->  Capacitor  ->  Android project + iOS project
```
- The web build folder (`dist` or `build`) is copied into the native projects.
- JS talks to native code through **plugins**.

## Quick start
```bash
npm i @capacitor/core @capacitor/cli
npx cap init            # app name + app id (com.example.app)
npm run build           # build the web app
npx cap add android
npx cap add ios
npx cap sync            # copy web build + update plugins
npx cap open android    # opens Android Studio
npx cap open ios        # opens Xcode
```

After every web code change: `npm run build` then `npx cap sync`.

## Using a plugin (example: Camera)
```bash
npm i @capacitor/camera
npx cap sync
```
```js
import { Camera, CameraResultType } from '@capacitor/camera';

const photo = await Camera.getPhoto({ resultType: CameraResultType.Uri });
```

## Key files
- `capacitor.config.ts`: app id, name, `webDir` (build folder)
- `android/`: native Android project
- `ios/`: native iOS project

## Requirements
- Android: Android Studio
- iOS: **Mac + Xcode** (can't build iOS on Windows or Linux)

## Capacitor vs React Native
| | Capacitor | React Native |
|---|---|---|
| UI | Web (WebView) | Native components |
| Reuse existing web app | Yes, easily | No, rewrite UI |
| Performance | Good for most apps | Better for heavy UI |
| Skills needed | Web only | React + native knowledge |

## When to use
- You already have a web app and want mobile apps fast.
- Not ideal for heavy animations or games.