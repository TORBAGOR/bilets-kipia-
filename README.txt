Как собрать APK из этого проекта
=================================

Вариант А (без установки Android Studio) - GitHub Actions:
  1. Создайте пустой репозиторий на github.com (можно приватный).
  2. Загрузите в него ВСЁ содержимое этой папки, включая скрытую папку .github
     (через веб-интерфейс: Add file -> Upload files, папки перетащить).
  3. Вкладка Actions -> workflow "build-apk" -> Run workflow.
  4. Через 3-5 минут в разделе Artifacts скачайте kipia-s190-debug.zip,
     внутри app-debug.apk. Перекиньте на телефон и установите
     (разрешить установку из неизвестных источников).

Вариант Б (на своём компьютере):
  Нужны: Node.js 20+, JDK 21, Android SDK (или Android Studio).
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
  APK появится в android/app/build/outputs/apk/debug/app-debug.apk

Примечания:
  - index.html в корне и www/index.html - одно и то же приложение.
    Правите контент - правьте www/index.html (или пересоберите корневой).
  - package.json и capacitor.config.json менять не нужно.
  - Debug-APK ставится на телефон как есть, подпись генерируется автоматически.
  - Для публикации в магазине нужен release-keystore и подпись apksigner.
