name: APK derle
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.7' }
      - run: unzip -o launcher.zip && cd launcher && gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: SadeLauncher
          path: launcher/app/build/outputs/apk/debug/app-debug.apk
