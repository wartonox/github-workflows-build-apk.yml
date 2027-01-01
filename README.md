name: Buat APK
on:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - name: Ekstrak zip
        run: unzip -o -q ./*.zip -d proyek
      - name: Siapkan Gradle
        id: versi
        run: |
          v=$(sed -n 's/.*gradle-\([0-9.]*\)-\(bin\|all\)\.zip.*/\1/p' proyek/gradle/wrapper/gradle-wrapper.properties)
          echo "gradle=$v" >> "$GITHUB_OUTPUT"
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: ${{ steps.versi.outputs.gradle }}
      - name: Buat debug keystore
        working-directory: proyek
        run: |
          [ -f debug.keystore ] || keytool -genkeypair -keystore debug.keystore -storepass android -keypass android -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug"
      - name: Build APK
        working-directory: proyek
        run: gradle :app:assembleDebug --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: tagunner-dsp-apk
          path: proyek/app/build/outputs/apk/debug/*.apk

