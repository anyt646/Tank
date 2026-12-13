name: Build APK
on: [workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      - name: Create Capacitor App
        run: |
          mkdir www
          unzip -o "*.zip" -d www/
          if [ ! -f www/index.html ]; then
            SUBDIR=$(find www -name "index.html" -exec dirname {} \; | head -n 1)
            cp -r "$SUBDIR"/* www/
          fi
          npm init -y
          npm install @capacitor/core @capacitor/cli @capacitor/android
          npx cap init "Tanki" "com.mygame.tanki" --web-dir=www
          npx cap add android
          sed -i 's/<activity/<activity android:screenOrientation="landscape" android:theme="@android:style\/Theme.NoTitleBar.Fullscreen"/' android/app/src/main/AndroidManifest.xml
          npx cap sync android
      - name: Build Debug APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Tanki-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
          
