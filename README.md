# Poschim Monai Para Marma Jubo Somaj

A responsive PWA starter for the community accounts and member-management system. The supplied logo is included in `assets/logo.webp`.

## What is included

- Responsive home screen with two-column colorful feature cards (mobile and desktop).
- Separate admin/member navigation, profile screen, notices, events, member groups, collections, dues, expenses and reports UI.
- PWA manifest and service worker shell cache for installing the website and opening the app shell offline.
- Capacitor configuration and dependencies for Android/iOS wrapper projects.
- Supabase SQL schema with Row Level Security policies for roles and private transaction history.
- Demo mode stores data in this browser only. It is useful for checking the interface, not for real community records.

## Important status / limitations

This ZIP is a **starter build**, not a production-ready accounting system yet. The UI and database design are a foundation. The current browser demo uses local storage; the Supabase sign-in and Google OAuth UI can be enabled after configuration, but the current CRUD screens do not yet push offline edits into Supabase automatically. Do not use Demo Mode for real financial records or treat it as cross-device sync. The SQL policies are a starting security layer and must be tested with real accounts before launch.

A production release still needs: finish Supabase CRUD + offline mutation queue/conflict handling, member self-registration/profile linking, admin role assignment screen, event group fee calculation and member transfers with audit trail, validation/testing, privacy policy/contact details, and platform store signing/release.

## 1. Run the website locally

You need Node.js 20+.

```bash
npm install
npm run start
```

Open the local URL printed by `serve`. You can also publish the folder to GitHub Pages, Netlify or another static host. For PWA service worker support, use HTTPS (localhost is also supported).

## 2. Configure Supabase (required for real accounts)

1. Create a Supabase project.
2. In Authentication > Providers, enable Email and Google. Configure the Google OAuth Client ID/Secret in Supabase and add your deployed URL to the allowed redirect URLs.
3. Run `sql/schema.sql` in the Supabase SQL Editor.
4. Sign up the five intended Main Admin accounts through the app after configuring the credentials.
5. In Supabase SQL Editor, find their UUIDs in `Authentication > Users` and set the five profiles to `main_admin` using the commented bootstrap statement at the bottom of `sql/schema.sql`. Do not give main-admin access to anyone else.
6. In `index.html`, replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY` with the project's Project URL and anon/public key. Never put the `service_role` key in frontend code or GitHub.
7. Create/assign member records and connect each member's auth profile to `profiles.member_id`. Only a Main Admin should assign roles. Sub-admin roles must be assigned by Main Admins.

**Security note:** RLS policies protect transaction rows so a member can read their own transaction history while admins can read all. Signed-in users can read the public member directory (name/address), events, notices and expenses as requested. Test policies using separate Main Admin, Sub-admin and Member accounts before importing actual data.

## 3. Android build

Install Node.js and Android Studio. In the project folder:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Build an APK/AAB from Android Studio. For later web changes run `npx cap sync android` again.

## 4. iOS build

iOS packaging requires macOS and Xcode:

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

You cannot create/sign a final iOS App Store build on Windows alone.

## 5. PC

The website works in modern desktop browsers. Users can install it as a PWA from Chrome/Edge. A separate Windows `.exe` installer is not included in this starter ZIP.

## Roles and permissions design

- `main_admin`: five designated accounts; all management permissions, role assignment and full financial ledger access.
- `sub_admin`: can create records and edit/delete only records they created; cannot manage roles or other admins' records.
- `member`: can view the public member directory, events, notices, expenses and reports; can view only their own transaction history and dues.

The SQL policy layer is authoritative; hiding buttons in the UI is not security. Never rely on frontend role checks alone.

## Suggested next step

Before public launch, complete and test the cloud data adapter and offline sync queue against the included SQL schema. For safety, use test data until that work is finished.
