name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
      - run: unzip -o tasamim_flutter.zip
      - run: bash build.sh
        working-directory: tasamim
      - uses: actions/upload-artifact@v4
        with:
          name: tasamim-apk
          path: tasamim/build/app/outputs/flutter-apk/app-release.apk
        
