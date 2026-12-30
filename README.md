# HACKER HUNTER AI — Complete local MVP source

Android application starter built with Kotlin and Jetpack Compose.

## Working in this build
- Dark cyber-security dashboard
- Manual emergency alarm using the phone's default alarm sound
- Local notifications for user-triggered test/security events
- Voice commands using Android speech recognition (device/provider availability required)
- Security checklist and account-recovery guidance
- Local incident log (in-memory for this MVP)
- Privacy-first design: no stealth tracking, credential collection, or unauthorized access

## What is NOT implemented
This app does not detect all logins across arbitrary third-party accounts. There is no universal Android API for that. Real alerts require official provider integrations and a backend. It cannot identify a hacker or retrieve a stranger's exact/live location. IP geolocation is approximate and not proof. It does not automatically send allegations or personal data to NCCIA.

## Build in Android Studio
1. Install current stable Android Studio and Android SDK.
2. Open this project folder.
3. Allow Gradle sync and install the SDK requested by Android Studio.
4. Run on a physical Android device or emulator (API 26+).
5. For notifications on Android 13+, grant notification permission when asked.

## Before public release
- Add a backend with authentication and strict access controls.
- Integrate only official security APIs for accounts owned/managed by the user.
- Use Firebase Cloud Messaging for server-side alerts if appropriate.
- Add encrypted persistent storage, privacy policy, consent flows, abuse controls, tests and independent security review.
- Any law-enforcement report must be reviewed and submitted by the account owner through an official channel.
