# Build Instructions for Google Play Store

## Prerequisites
- Flutter SDK installed
- Android SDK installed
- Java Development Kit (JDK) 11 or higher

## Step 1: Update Configuration

### 1.1 Update API URL
Edit `flutter_app/lib/config/api_config.dart` and update the `baseUrl`:
```dart
static const String baseUrl = 'YOUR_PRODUCTION_API_URL';
```

### 1.2 Update App Version
Edit `flutter_app/pubspec.yaml`:
```yaml
version: 1.0.0+1
```

## Step 2: Create Release Keystore

```bash
cd flutter_app/android/app

keytool -genkey -v -keystore release.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias legend-key
```

## Step 3: Create Key Properties File

Create `flutter_app/android/key.properties`:
```properties
storePassword=YOUR_PASSWORD
keyPassword=YOUR_PASSWORD
keyAlias=legend-key
storeFile=key.jks
```

## Step 4: Build Release APK

```bash
cd flutter_app

# Clean build
flutter clean

# Get dependencies
flutter pub get

# Build release APK
flutter build apk --release
```

The APK will be located at:
`flutter_app/build/app/outputs/flutter-app-release.apk`

## Step 5: Build App Bundle (Recommended)

```bash
flutter build appbundle --release
```

The AAB file will be at:
`flutter_app/build/app/outputs/bundle/release/app-release.aab`

## Step 6: Upload to Play Store

1. Go to [Google Play Console](https://play.google.com/console)
2. Create a new application
3. Complete all required information:
   - App name
   - Category
   - Content rating
   - Privacy policy (see PRIVACY_POLICY.md)
   - Terms of service (see TERMS_OF_SERVICE.md)
4. Upload the AAB file
5. Submit for review

## Important Notes

- **API Backend:** Ensure your Node.js backend is deployed and accessible
- **Minimum SDK:** API level 21
- **Target SDK:** Latest stable version
- **Permissions:** Already configured in AndroidManifest.xml
- **Testing:** Test on multiple devices before submission
- **Signing:** App signing is important for security

## Troubleshooting

### Build fails with Java errors
- Ensure Java 11+ is installed
- Set `JAVA_HOME` environment variable

### APK too large
- Enable ProGuard/R8 in `android/app/build.gradle`
- Remove unused dependencies

### Connection timeout errors
- Update API URL in `api_config.dart`
- Check backend server is running

---

For more help, visit: https://flutter.dev/docs/deployment/android
