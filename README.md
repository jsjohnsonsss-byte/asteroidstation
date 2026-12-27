# Asteroid Station — космическая добывающая станция
Разработчик: VELNORA STUDIOS
applicationId: com.velnora.asteroidstation
versionName: 1.0.0
versionCode: 1

Android WebView: app/src/main/assets/www/index.html
AGP 8.13.2; Gradle 8.13; Java 17; SDK 36

## Первое испытание
Распакуйте архив и загрузите содержимое в корень репозитория.
Проверьте .github/workflows/build-android.yml.
Actions → Android build → Run workflow → debug-apk.
Результат находится в Artifacts успешного запуска.
Debug-подпись разных запусков может отличаться.

## Подписанный выпуск
Создайте постоянный ключ отдельно официальным keytool или Android Studio.
Сохраните защищённые резервные копии ключа и паролей.
Settings → Secrets and variables → Actions:
ANDROID_KEYSTORE_BASE64 — содержимое keystore в Base64.
ANDROID_KEYSTORE_PASSWORD — пароль хранилища.
ANDROID_KEY_ALIAS — имя ключа.
ANDROID_KEY_PASSWORD — пароль ключа.
Не размещайте ключи в репозитории.
Не передавайте секреты непроверенным workflow или Gradle-сценариям.
Для выпуска выберите release-apk либо release-aab.
Для обновления сохраните applicationId и совместимую подпись.
Увеличьте versionCode перед новым выпуском.
При Play App Signing ключ загрузки отличается от ключа подписи приложения.

## Ограничения
INTERNET не запрашивается. Внешние подключения отключены.
Выбор документов выполняется через системный интерфейс Android.
Экспорт Blob не гарантируется. Проверяйте сохранения на устройстве.
Ориентация может переопределяться системой на больших экранах.
ZIP не является готовым APK.
Для локального wrapper используйте gradle wrapper --gradle-version 8.13.
