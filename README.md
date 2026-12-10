# SalamaShield Android starter project

This is a native Android Kotlin starter app for the SalamaShield concept.

## Included
- Home screen
- User-submitted SMS pattern checker
- Basic URL structure checker
- Security education screen
- In-memory scan history
- No SMS-reading permission and no network transmission

## Important limitations
This is an early prototype, not production-grade cybersecurity software. It uses simple heuristics, has no live phishing intelligence feed, does not inspect incoming SMS automatically, and cannot certify that a website is safe. It has not been security-audited or compiled in this environment.

## Build
Open this folder in Android Studio on a computer with Android SDK installed, allow Gradle sync, then select Build > Build Bundle(s) / APK(s) > Build APK(s). The debug APK is normally under `app/build/outputs/apk/debug/`.

For a release, configure a release signing key securely and never share or commit that key. A signed APK can be installed directly on a compatible Android device. Google Play publication uses an Android App Bundle (AAB), not an APK upload for new apps.

## Package identity
`com.salamashield.security`

Choose the final package name before public release; changing it later creates a separate app listing.

## Before public launch
- Add a privacy policy and support contact.
- Conduct security, privacy, accessibility and device-compatibility testing.
- Add reputable URL reputation checks with appropriate commercial terms.
- Review Google Play policies and account eligibility.
