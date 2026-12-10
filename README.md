name: Compilar APK xOS 16 Desktop Launcher

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar código del repositorio
        uses: actions/checkout@v4

      - name: Verificar archivos del proyecto
        run: |
          if [ ! -f package.json ]; then
            echo "ERROR: No se encontró package.json en la raíz. Descomprime el ZIP antes de subir los archivos a GitHub."
            exit 1
          fi

      - name: Configurar Node.js 22
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Instalar dependencias y compilar interfaz xOS 16
        run: |
          npm install --no-audit --no-fund
          npm run build

      - name: Copiar bundle compilado a assets de Android
        run: |
          rm -rf android/app/src/main/assets
          mkdir -p android/app/src/main/assets
          cp -r dist/. android/app/src/main/assets/

      - name: Configurar Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Configurar Android SDK
        uses: android-actions/setup-android@v3

      - name: Aceptar licencias de Android SDK
        run: yes | sdkmanager --licenses > /dev/null 2>&1 || true

      - name: Configurar Gradle 8.10.2
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.10.2'

      - name: Compilar APK Debug instalable
        working-directory: android
        run: gradle assembleDebug --no-daemon --stacktrace

      - name: Subir APK compilado como Artefacto
        uses: actions/upload-artifact@v4
        with:
          name: xOS-16-Desktop-Launcher-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
