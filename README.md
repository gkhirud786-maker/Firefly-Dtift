# Firefly Drift: build the APK

Needs: Node.js 18+, Android Studio (includes the Android SDK and JDK 17).

1. In this folder run:
   npm install
   npx cap add android
   npx cap sync android

2. Build a test APK:
   cd android
   ./gradlew assembleDebug          (Windows: gradlew.bat assembleDebug)

   Your APK is at:
   android/app/build/outputs/apk/debug/app-debug.apk

   Copy it to your phone and open it (allow "install unknown apps" if asked).

Or open the android folder in Android Studio and press Run with a phone connected.

For the Play Store, use Build > Generate Signed Bundle / APK in Android Studio.
Change "appId" in capacitor.config.json to your own ID (for example com.yourname.fireflydrift) before publishing.

To lock the game to portrait, add android:screenOrientation="portrait" to the
<activity> tag in android/app/src/main/AndroidManifest.xml.
