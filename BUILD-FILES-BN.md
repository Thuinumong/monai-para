# Android, Windows PC ও iOS Build

| Platform | Workflow | Output |
|---|---|---|
| Android | `.github/workflows/android-build.yml` | Debug APK + Release AAB (signing ছাড়া AAB Play Store-ready নয়) |
| Windows PC | `.github/workflows/windows-pc-build.yml` | EXE installer + portable EXE |
| iOS | `.github/workflows/ios-build.yml` | iOS Simulator `.app` (iPhone IPA নয়) |

GitHub-এ `.github` hidden directory-সহ সব project files push করো। এরপর Actions থেকে workflow চালাও এবং Artifacts download করো।

**গুরুত্বপূর্ণ:** এই build workflow গুলো app package তৈরি করে; এগুলো cloud sync, Google sign-in, production database security বা financial data backup নিজে থেকে চালু করে না। iPhone-এর signed IPA/App Store build করতে Apple Developer signing, certificate এবং provisioning profile দরকার।
