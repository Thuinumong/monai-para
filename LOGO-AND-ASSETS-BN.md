# Logo ও সব Asset কোথায় ব্যবহার হবে

এই ZIP-এ তোমার দেওয়া লোগো থেকে তৈরি ও কপি করা সব প্রয়োজনীয় ফাইল `assets/` ফোল্ডারে আছে। GitHub-এ **পুরো assets folder** upload করবে; আলাদা করে প্রতিটি icon বসাতে হবে না।

| ফাইল | ব্যবহার |
|---|---|
| `assets/brand/logo-original-white.webp` | তোমার দেওয়া মূল লোগো |
| `assets/brand/logo-transparent.png` | App header, login |
| `assets/brand/logo-horizontal.svg` | Banner / letterhead / footer |
| `assets/icon.png` | 1024×1024 app icon source |
| `assets/icon-192.png`, `icon-512.png` | PWA install icons |
| `assets/icon-maskable-512.png` | Android maskable icon |
| `assets/apple-touch-icon.png` | iPhone/iPad home screen |
| `assets/favicon.ico`, `favicon.svg`, `favicon-16/32/48.png` | Browser tab icon |
| `assets/splash.png` | General splash source |
| `assets/native/ios-app-icon-1024.png` | iOS app icon source |
| `assets/native/splash-android-1080x1920.png` | Android splash source |
| `assets/native/splash-iphone-1170x2532.png` | iPhone splash source |

## কীভাবে আপলোড করবে
ZIP extract করে সব ফাইল GitHub repository root-এ দেবে। `assets` folder-সহ structure অক্ষত রাখবে। HTML-এ logo/favicon paths আগে থেকেই যুক্ত।

## Native icon generate
```bash
npm install
npm run assets:generate
```
তারপর Capacitor platform add/sync করো। Android Studio/Xcode-এ build করার আগে generated icon/splash দেখে নেবে।
