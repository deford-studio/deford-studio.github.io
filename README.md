# Страницы для клиентов – deford-studio.github.io

Правило Артёма 20.12.2026: всё, что уходит клиенту (КП, отчёты, разборы, брифы, исследования), – здесь, адрес `https://deford-studio.github.io/<папка>/`. Внутреннее для Артёма – в `~/Sites/razbory` (tema-mail/razbory).

- Локально: `~/Sites/klientam`, репо `deford-studio/deford-studio.github.io`.
- Папка: `<клиент>-<что>` латиницей через дефис, без хэша: `mds-kp`, `grafit-ekb-analiz`, `evolution-brif`. Повтор – `-2` или дата `-2026-12`.
- Сборка: `~/.claude/shablony/artefakt.py ~/Sites/klientam/<папка>` → `git add <папка>` (не `-A`) → push → `~/.claude/shablony/proverka-artefakta.sh <ссылка>`.
- Репо публичное: без телефонов клиентов, цифр Метрики, токенов и нашей кухни. Поисковикам закрыто (robots.txt + noindex).
