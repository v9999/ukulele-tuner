# Afinador de Ukulele (offline)

## Opção A: APK pelo GitHub (sem instalar nada)
1. Crie um repositório no GitHub e envie esta pasta (branch main).
2. Aba Actions > "Build APK" > Run workflow (ou aguarde o push rodar sozinho).
3. Ao terminar, baixe o artefato "afinador-ukulele-apk" (zip com app-debug.apk).
4. Passe o APK para o Android e instale (permita "fontes desconhecidas").

## Opção B: compilar no seu PC (Node 18+, JDK 17, Android SDK)
    npm install
    npx cap add android
    # adicione em android/app/src/main/AndroidManifest.xml, dentro de <manifest>:
    #   <uses-permission android:name="android.permission.RECORD_AUDIO" />
    #   <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    npx cap sync android
    cd android && ./gradlew assembleDebug
    # APK: android/app/build/outputs/apk/debug/app-debug.apk

## Opção C: sem APK (PWA)
Hospede a pasta www/ em HTTPS, abra no Chrome do Android e use "Instalar app".
