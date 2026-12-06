# andegar-atelier
name: Build Mandegar Ateli: Build Mandegar Atelier APKer APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Extract project
        run: unzip mandegar-atelier-android-studio.zip

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        run: |
          cd mandegar-atelier
          gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: Mandegar-Atelier-APK
          path: mandegar-atelier/app/build/outputs/apk/debug/app-debug.apk
