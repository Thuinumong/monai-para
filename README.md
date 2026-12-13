# Poschim Monai Para Marma Jubo Somaj

Responsive local-first community management app prototype for Website, installable PWA, Android and iOS wrapper.

## Included features in this build
- Two-column colorful home dashboard cards.
- Mobile browser Back button and keyboard Enter submission.
- Local offline storage using browser LocalStorage; app shell caching using Service Worker.
- Login/Sign up demo flow; demo roles for Main Admin, Sub-admin and Member.
- Admin navigation: Dashboard, Members, Notice, Events, Collections, Dues & Extra, Expenses, Reports, Settings.
- Members: Boys/Girls, four groups (Most Senior, Senior, Junior, Others), add/edit and group transfer without deleting history.
- Event fees: fixed fee per gender/group plus individual member fee override.
- Collections: dues and extra preview before accepting payment; receipt printing.
- Notices, expenses, reports, CSV export, JSON backup/restore.
- Member dashboard hides other people's collection activity; profile shows own dues, extra and transaction history.
- Member directory exposes names and addresses; events and public notices visible to members.
- Five-main-admin cap in demo role manager; sub-admin record ownership checks in demo UI.
- Original logo plus transparent logo, app icons, PWA/maskable icons, favicon, Apple touch icon and splash art.

## Important implementation status
This package is a **local-first functional prototype**, not yet a production financial system:
- Local demo accounts and browser storage are not secure authentication and do not sync across devices.
- Google Login button needs Supabase Auth + Google OAuth credentials.
- Cross-device Auto Sync and conflict-safe offline queue need a connected Supabase data adapter; this build does not claim those are active.
- Frontend role checks are not a security boundary. The SQL RLS schema is a foundation and must be tested/audited before real financial data.
- Sub-admin ownership checks are demonstrated in the local UI; enforce the same rules with RLS in production.
- Android/iOS platform projects are generated using Capacitor commands; this ZIP does not contain signed APK/AAB/IPA. iOS release requires macOS + Xcode.
- Member sign-up to member record linking, admin invitation flow and password reset require cloud auth configuration.

Do not use Local Demo Mode for actual money collection records.

## Run on PC
Install Node.js 20+ and run:
```bash
npm install
npm run start
```
Open the local URL printed in terminal. For GitHub Pages, upload all files and folders in this package to the repository root, then enable Pages from `main` / root.

## Android
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Build APK/AAB using Android Studio.

## iOS (macOS only)
```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```
Archive and sign with Xcode and an Apple Developer account.

## Supabase preparation
1. Create a Supabase project.
2. Enable Email provider and Google provider in Authentication.
3. Configure Google OAuth client and allowed redirect URLs.
4. Run `sql/schema.sql` in SQL Editor.
5. Create five trusted Main Admin accounts and assign `profiles.role='main_admin'` using SQL Editor.
6. Configure profile/member linking and verify RLS with separate Main Admin, Sub-admin and Member test accounts.
7. Implement and test cloud data adapter + offline mutation queue before real usage.
8. Only use the public anon/publishable key in browser; never expose service_role key.

## Brand assets
See `LOGO-AND-ASSETS-BN.md` for every included logo/icon file and exact placement.


## Android and iOS native builds

This repository is configured to generate Capacitor native projects in CI. The Android GitHub Actions workflow produces a debug APK for device testing and an AAB. A Play Store-ready signed AAB requires a private upload keystore and the four GitHub Actions secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_ALIAS`, `ANDROID_KEYSTORE_PASSWORD`, and `ANDROID_KEY_PASSWORD`. Never commit the keystore.

The iOS workflow currently builds an iOS Simulator `.app` for verification. A distributable iPhone IPA/App Store archive must be signed on macOS using an Apple Developer Team, distribution certificate, and provisioning profile in Xcode. This project cannot produce a signed iOS IPA on Windows or Linux.

### Build locally

- Android: install Node.js 22, JDK 21 and Android Studio/SDK; run `npm install`, `npx cap add android`, `npx cap sync android`, then `npx cap open android`. In Android Studio choose **Build > Generate Signed Bundle / APK**.
- iOS: on a Mac with Xcode, run `npm install`, `npx cap add ios`, `npx cap sync ios`, `npx cap open ios`; set the Team and Bundle Identifier under Signing & Capabilities, then use **Product > Archive**.

**Important:** the app's existing authentication and data layer is still local-demo storage. Native packaging does not by itself enable secure multi-user cloud login, shared database sync, or production financial records. Configure and test Supabase Auth/Database/Row Level Security and backup before using this app for real community collections.

## Native build workflows

The repository includes GitHub Actions workflows under `.github/workflows/`:
- `android-build.yml`: Android APK and AAB artifacts.
- `windows-pc-build.yml`: Windows PC EXE installer and portable EXE.
- `ios-build.yml`: iOS Simulator app artifact. A signed iPhone IPA requires Apple signing credentials and provisioning.

Keep the hidden `.github` directory when uploading/pushing the repository. See `BUILD-FILES-BN.md` and `.github/workflows/README-BN.md` for Bangla instructions.
