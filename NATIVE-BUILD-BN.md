# Android ও iOS Build — বাংলা নির্দেশিকা

## Android APK / AAB
1. GitHub-এ নতুন repository-তে ZIP-এর সব ফাইল upload করো।
2. **Actions** tab খুলে `Android APK and AAB` workflow নির্বাচন করো।
3. **Run workflow** চাপো। Workflow শেষ হলে `android-apk-aab` artifact download করো।
4. APK ফোনে test করার জন্য। Play Store-এ দিতে হলে signed AAB দরকার।

### Play Store signing
নিজের upload keystore তৈরি করে নিরাপদে backup রাখবে। GitHub → Settings → Secrets and variables → Actions-এ এই চারটি secret যোগ করতে হবে:
- `ANDROID_KEYSTORE_BASE64` — keystore ফাইলের Base64 text
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_PASSWORD`

Keystore কখনো repository-তে upload করবে না। Keystore হারালে ভবিষ্যৎ update জটিল হতে পারে।

## iPhone / iOS
1. GitHub Actions-এ `iOS build` workflow চালাও। এটি iOS Simulator-এর `.app` তৈরি করবে; iPhone-এ install করার IPA নয়।
2. iPhone-এর জন্য signed IPA/App Store build করতে Mac, Xcode, Apple Developer Team, Distribution Certificate এবং Provisioning Profile লাগবে।
3. Mac-এ repository clone করে `npm install`, `npx cap add ios`, `npx cap sync ios`, `npx cap open ios` চালাও। Xcode → Signing & Capabilities-এ নিজের Team নির্বাচন করে **Product → Archive** করো।

## সতর্কতা
বর্তমান Login ও data storage local demo। Capacitor দিয়ে APK/IPA বানালেই Google Login বা একাধিক ডিভাইসে Auto Sync চালু হয় না। বাস্তব সদস্য ও আর্থিক হিসাব ব্যবহারের আগে Supabase Auth, Database, Row Level Security, cloud sync এবং backup সম্পূর্ণ করতে হবে।
