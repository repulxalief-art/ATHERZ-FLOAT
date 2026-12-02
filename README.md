name: Build ATHERZ FLOAT APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'ATHERZ_FLOAT_Android_Studio_Project.zip'
      - '.github/workflows/android.yml'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Extract project
        run: unzip -o ATHERZ_FLOAT_Android_Studio_Project.zip -d project

      - name: Fix Java version
        working-directory: project
        run: |
          sed -i 's/JavaVersion.VERSION_1_8/JavaVersion.VERSION_17/g' app/build.gradle

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: project
        run: gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: ATHERZ-FLOAT-APK
          path: project/app/build/outputs/apk/debug/*.apk
