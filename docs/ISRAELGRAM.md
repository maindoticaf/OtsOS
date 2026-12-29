# IsraelGram в OtsOS

IsraelGram можно поставить внутри системы одной командой — без копирования чьих-либо личных данных.

## Установка

После загрузки OtsOS:

```sh
doas ots get israelgram
```

Либо включить в `/etc/ots/system.conf`:

```ini
[apps]
israelgram = true
```

и выполнить:

```sh
doas ots apply
```

Запуск из консоли или меню JWM:

```sh
israelgram
```

## Откуда берётся файл

URL публичного Linux-релиза задаётся в `/etc/ots/apps.conf`:

- `israelgram_url` — ссылка на `.tar.gz` или `.AppImage` из публичных релизов `https://github.com/maindoticaf/IsraelGram/releases`
- `israelgram_sha256` — необязательная контрольная сумма SHA-256

Исходный код и сборка релизов: `https://github.com/maindoticaf/IsraelGram` (см. `RELEASE.md` и `Portable/Linux/IsraelGram`).

В репозитории OtsOS хранятся только публичные файлы: иконка, `.desktop`, скрипт загрузки и конфиг с публичным URL. Никаких аккаунтов, сессий, токенов, переписок и локальных настроек IsraelGram здесь нет.

## Важно

OtsOS рассчитана на 256 МБ ОЗУ и musl libc, а IsraelGram — Qt-клиент на C++. Для работы нужен собранный под Linux x86_64 (желательно statically/AppImage или musl-совместимый) релиз IsraelGram. Пока такого релиза нет, `ots get israelgram` вернёт ошибку загрузки — сама интеграция в OtsOS уже готова.

В IsraelGram включён автоматический режим Performance Mode: на OtsOS он включается сразу при старте, ограничивает фоновые потоки и кэш картинок и уступает ресурсы системе.
