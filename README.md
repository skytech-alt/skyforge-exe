# skyforge-exe

Пакет для компиляции и упаковки скриптов **SkyForge** (`.skf`) в автономные исполняемые `.exe` файлы.

## Установка
```bash
SkyForge install skyforge-exe --trust
```

## Использование
```javascript
пусть exe = подтянуть "skyforge-exe"

// Простая сборка консольного приложения
exe.собрать("game.skf")

// Сборка GUI без окна консоли и со своей иконкой
exe.собрать("app.skf", "MyProgram", истина, "icon.ico")
```
