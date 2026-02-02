upload
Codesigning CI — required secrets

This project includes optional CI jobs to produce signed Android AAB/APK and signed iOS IPA. These jobs run only when the required secrets are present in GitHub Actions secrets.

Android secrets (all required):
- `ANDROID_KEYSTORE_BASE64` — base64-encoded `.jks` keystore file
- `ANDROID_KEYSTORE_PASSWORD` — keystore store password
- `ANDROID_KEY_PASSWORD` — key password
- `ANDROID_KEY_ALIAS` — key alias

How to create the base64 value (local):
```bash
base64 -w 0 my-release-key.jks > keystore.b64
# then copy the contents of keystore.b64 into the secret value
```

iOS secrets (all required):
- `IOS_P12_BASE64` — base64-encoded `.p12` signing certificate
- `IOS_P12_PASSWORD` — password for the `.p12` certificate
- `IOS_PROFILE_BASE64` — base64-encoded provisioning profile (.mobileprovision)

How to create the base64 values (local):
```bash
base64 -w 0 signing_cert.p12 > cert.b64
base64 -w 0 MyProfile.mobileprovision > profile.b64
```

Notes and caveats:
- iOS codesigning on CI requires Apple developer credentials and valid provisioning profiles. The provided job imports the `.p12` into a temporary keychain and installs the provisioning profile; depending on your setup you may need additional steps (e.g., register devices for ad-hoc, use `fastlane match`, or provide Apple App Store Connect API keys).
- Android signing writes `android/key.properties` and places `key.jks` at `android/app/key.jks`. Ensure your `android/app/build.gradle` references `key.properties` (default Flutter projects already support this pattern).
- Keep your secrets safe — use GitHub repository or organization secrets.

If you'd like, I can:
- add a `fastlane` setup for iOS automatic provisioning and App Store upload, or
- add instructions to rotate or re-encrypt keys.

