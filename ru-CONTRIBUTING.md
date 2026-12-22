**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | Русский | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

---

<!--
  ======================================================================
   PIXEL PROP BUILDER  ::  browsable, auto-updated archive of real Pixel build.prop data
   Straight from Google's official factory and OTA images: full, all partitions, with vbmeta.digest.

   Copyright (C) 2026  VictorGabriel7Dev
   SPDX-License-Identifier: GPL-3.0-or-later

   Free software under the GNU GPL v3 or later. Copyleft: distribute a modified
   version and you MUST offer its source under the same terms.

   Site      : https://victorgabriel.dev
   Source    : https://github.com/VictorGabriel7Dev/build.prop
   GitHub    : @VictorGabriel7Dev https://github.com/VictorGabriel7Dev
   Telegram  : @VictorGabriel_Dev https://t.me/VictorGabriel_Dev
   Discord   : @VictorGabriel.dev https://discord.com/users/1481407654458036265
   LinkedIn  : in/victorgabriel-dev https://www.linkedin.com/in/victorgabriel-dev
   Instagram : @VictorGabriel_Dev https://www.instagram.com/VictorGabriel_Dev
   WhatsApp  : @VictorGabriel_Dev https://wa.me/@VictorGabriel_Dev
   E-mail    : contato@victorgabriel.dev
  ======================================================================
-->

> **Languages:** [English](ru-CONTRIBUTING) · [العربية](ru-CONTRIBUTING) · [Čeština](ru-CONTRIBUTING) · [Deutsch](ru-CONTRIBUTING) · [Español](ru-CONTRIBUTING) · [فارسی](ru-CONTRIBUTING) · [Français](ru-CONTRIBUTING) · [हिन्दी](ru-CONTRIBUTING) · [Bahasa Indonesia](ru-CONTRIBUTING) · [Italiano](ru-CONTRIBUTING) · [日本語](ru-CONTRIBUTING) · [한국어](ru-CONTRIBUTING) · [Nederlands](ru-CONTRIBUTING) · [Polski](ru-CONTRIBUTING) · [Português](ru-CONTRIBUTING) · Русский · [Svenska](ru-CONTRIBUTING) · [ไทย](ru-CONTRIBUTING) · [Türkçe](ru-CONTRIBUTING) · [Українська](ru-CONTRIBUTING) · [Tiếng Việt](ru-CONTRIBUTING) · [中文](ru-CONTRIBUTING)

---

# Участие в проекте

Спасибо за ваш интерес к **Pixel Prop Builder**. Этот репозиторий представляет собой автоматически обновляемый архив реальных данных `build.prop` для Pixel, плюс небольшой инструментарий, который их извлекает. Вклад приветствуется, как от людей, так и от агентов.

## Что представляет собой этот проект

Файлы `.prop` и `index.json` **генерируются** из официальных заводских и OTA-образов Google скриптами в этом репозитории и `.github/workflows/build.yml`. Они не пишутся вручную. Конвейер автоматически поддерживает корпус в актуальном состоянии и выпускает датированный релиз (`build-YYYYMMDD`) для каждой волны.

## Как помочь

- **Устройство отсутствует, неправильное или устаревшее?** Откройте issue с кодовым именем устройства и каналом (stable/beta/canary). Архив следует за тем, что Google фактически публикует, поэтому устройство появляется только после того, как образ становится доступным.
- **Улучшите инструментарий.** Исправления для `requirements.sh`, `download_latest_ota_build.sh`, `extract_images.sh`, `build_props.sh`, `collect_prop.sh`, `pixel_fullprop.py`, `pixel_factory.py` или `gen_index.py` приветствуются: лучшее покрытие менеджеров пакетов, более надёжная обработка образов, более понятные ошибки.
- **Переводы.** README поставляется на 22 языках, а документация в `docs/<lang>/`. Сохраняйте перевод верным английскому оригиналу и не трогайте цели ссылок, код или пути.

## Правила

- **Не редактируйте вручную файлы `.prop` или `index.json`.** Они регенерируются. Ручное изменение перезаписывается на следующей волне. Вместо этого исправляйте экстрактор.
- **Английский** для кода, комментариев и сообщений коммитов.
- Сохраняйте извлечение **низкозатратным по памяти и детерминированным** (по одному разделу за раз), так, как уже работают скрипты.
- Запустите `./requirements.sh`, затем извлечение локально, чтобы проверить изменение инструментария перед открытием PR.

## ИИ и агенты

Участники-агенты приветствуются и оцениваются по той же планке проверки, что и люди. `index.json` представляет собой машиночитаемый контракт, а каждый `.prop` является обычным файлом ключ/значение. См. [`AI-AGENTS.md`](ru-AI-AGENTS) для контракта данных.

## Лицензия

Внося вклад, вы соглашаетесь с тем, что ваш вклад лицензируется в соответствии с **GNU GPL-3.0-or-later** проекта.

<!-- doc-footer -->

---

> _Эта документация создана с помощью Claude (Anthropic) и поддерживается VictorGabriel7Dev. Исправления и улучшения приветствуются, см. [CONTRIBUTING.md](ru-CONTRIBUTING)._
