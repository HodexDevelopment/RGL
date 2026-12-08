# RGL

Лаунчер-оболочка для Android в стиле Rockstar Games Launcher. Открывает локальный `WebView` в альбомной ориентации и запускает установленную игру по `package name`. Самой игры внутри нет.

## Что нужно перед сборкой

1. Вписать `package name` своей сборки в два файла:
   - `app/src/main/AndroidManifest.xml` — в `<queries>`
   - `app/src/main/assets/index.html` — в `gtaPackage`
2. Положить 4 картинки в `app/src/main/assets/` (регистр важен):
   - `gtav_bg.png`
   - `gtav_icon.png`
   - `gtav_logo.png`
   - `gtav_news.png`

## Как собрать APK

1. Открой вкладку **Actions** и запусти **Build APK** (или сделай коммит).
2. Дождись зелёной галочки и скачай артефакт `app-debug`.
3. Распакуй `.zip` и установи `app-debug.apk`.
4. На Android разреши установку из браузера или проводника.

## Если кнопка `PLAY` не запускает игру

- Проверь, что `package name` в `AndroidManifest.xml` и `index.html` совпадает символ в символ.
- Убедись, что игра вообще установлена на устройстве.
- Если видишь белый экран — проверь путь `app/src/main/assets/index.html`.

## Примечание

Неофициальный проект, не связан с Rockstar Games. Не добавляй в репозиторий чужие ассеты, если не хочешь проблем с жалобами.
