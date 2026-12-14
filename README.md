.github/workflows/build-apk.yml
Sin el espacio inicial.
name: Crear APK CONTROL 2CV

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Preparar proyecto
        run: |
          unzip CONTROL_2CV_Proyecto_Android.zip -d proyecto

      - name: Compilar APK
        run: |
          cd proyecto/CONTROL_2CV_Android
          gradle assembleDebug

      - name: Descargar APK
        uses: actions/upload-artifact@v4
        with:
          name: CONTROL_2CV_APK
          path: proyecto/CONTROL_2CV_Android/app/build/outputs/apk/debug/app-debug.apk
          
