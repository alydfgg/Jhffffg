name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '11'
      - name: Unzip
        run: unzip -q PatternStudio.zip -d app_src
      - name: Build
        run: |
          cd "$(dirname "$(find app_src -name gradlew | head -n 1)")"
          bash gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: app_src/**/*.apk
