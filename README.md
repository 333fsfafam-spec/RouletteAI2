
name: Compilar Roulette AI APK

on:
  push:
    branches:
      - principal
  workflow_dispatch:

permissions:
  contents: read

jobs:
  construir-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repositorio
        uses: actions/checkout@v4

      - name: Instalar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Descomprimir proyecto
        run: |
          mkdir -p app-source
          ZIP_PATH=$(find . -maxdepth 2 -type f -iname "*.zip" | head -n 1)

          if [ -z "$ZIP_PATH" ]; then
            echo "No se encontró el archivo ZIP del proyecto."
            exit 1
          fi

          unzip -q "$ZIP_PATH" -d app-source

      - name: Localizar proyecto Android
        run: |
          WRAPPER=$(find app-source -type f -name gradlew | head -n 1)

          if [ -z "$WRAPPER" ]; then
            echo "No se encontró gradlew dentro del ZIP."
            echo "El proyecto necesita el Gradle Wrapper."
            exit 1
          fi

          PROJECT_DIR=$(dirname "$WRAPPER")
          echo "PROJECT_DIR=$PROJECT_DIR" >> $GITHUB_ENV
          chmod +x "$WRAPPER"

      - name: Compilar APK
        run: |
          cd "$PROJECT_DIR"
          ./gradlew assembleDebug

      - name: Guardar APK
        uses: actions/upload-artifact@v4
        with:
          name: RouletteAI-APK
          path: app-source/**/build/outputs/apk/debug/*.apk
          if-no-files-found: error
