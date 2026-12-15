**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | Українська | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

---

<!--
  ======================================================================
   PIXEL PROP BUILDER  ::  browsable, auto-updated archive of real Pixel build.prop data
   Straight from Google's official factory and OTA images - full, all partitions, with vbmeta.digest.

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

> **Languages:** [English](uk-AI-AGENTS) · [العربية](uk-AI-AGENTS) · [Čeština](uk-AI-AGENTS) · [Deutsch](uk-AI-AGENTS) · [Español](uk-AI-AGENTS) · [فارسی](uk-AI-AGENTS) · [Français](uk-AI-AGENTS) · [हिन्दी](uk-AI-AGENTS) · [Bahasa Indonesia](uk-AI-AGENTS) · [Italiano](uk-AI-AGENTS) · [日本語](uk-AI-AGENTS) · [한국어](uk-AI-AGENTS) · [Nederlands](uk-AI-AGENTS) · [Polski](uk-AI-AGENTS) · [Português](uk-AI-AGENTS) · [Русский](uk-AI-AGENTS) · [Svenska](uk-AI-AGENTS) · [ไทย](uk-AI-AGENTS) · [Türkçe](uk-AI-AGENTS) · Українська · [Tiếng Việt](uk-AI-AGENTS) · [中文](uk-AI-AGENTS)

---

# AI агенти

Цей корпус створено для споживання програмами та агентами, а не лише для читання людьми. Ця сторінка є контрактом даних.

## Що ви отримуєте

- **`index.json`** у корені репозиторію: машиночитаний маніфест, що зіставляє кожен пристрій з його каналами, кожен з яких містить нещодавні складання та поля відбитка найновішого. Це точка входу, читайте його першим.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: повний, об'єднаний `build.prop` для одного конкретного пристрою та складання. Звичайні рядки `key=value`, по одному на властивість.
- **Датовані релізи** з тегом `build-YYYYMMDD`: кожен `.prop` додається окремо, плюс `index.json`. Стежте за релізами, щоб отримувати сповіщення про кожну хвилю.

## Структура `index.json`

`devices` зіставляє кожне кодове ім'я з його апаратними метаданими (`model`, `soc`, `first_api_level`) та картою `channels`. Кожен канал (`release`, `beta`, `canary`) несе поля свого найновішого складання плюс список `builds` із нещодавніми складаннями, від найновішого:

```json
{
  "generated": "2026-12-15T05:59:47Z",
  "devices": {
    "akita": {
      "model": "Pixel 8a",
      "soc": "Google Tensor G3",
      "first_api_level": 34,
      "channels": {
        "release": {
          "latest": "akita/akita_16937301.prop",
          "build": "CP4A.261205.008.B2",
          "incremental": "16937301",
          "security_patch": "2026-12-05",
          "android": "17",
          "vbmeta_digest": "<sha256 hex>",
          "source": "ci",
          "builds": [
            {
              "prop": "akita/akita_16937301.prop",
              "build": "CP4A.261205.008.B2",
              "incremental": "16937301",
              "security_patch": "2026-12-05",
              "android": "17",
              "vbmeta_digest": "<sha256 hex>"
            }
          ]
        }
      }
    }
  }
}
```

Імена полів стабільні. З часом можуть додаватися нові поля, але наявні не перейменовуються. Використовуйте поле `latest` (або будь-яке `builds[].prop`), щоб знайти `.prop`, не реконструюйте шлях вручну.

## Структура `.prop`

Кожен `.prop` - це **повний** набір властивостей для цього складання, об'єднаний з **усіх розділів** (system, system_ext, product, vendor, odm та образів `_dlkm`), плюс хеш перевіреного завантаження `ro.boot.vbmeta.digest`. Це звичайний файл властивостей: `key=value`, по одному на рядок, коментарі починаються з `#`. Розбирайте його як стандартний `build.prop` Android.

## Як споживати

1. Отримайте `index.json` (raw з репозиторію або з ресурсу останнього релізу).
2. Виберіть потрібний пристрій і канал, прочитайте його `file`.
3. Отримайте цей `.prop` (raw з репозиторію або відповідний ресурс релізу).
4. Розберіть рядки `key=value`, ігноруйте рядки коментарів.

Віддавайте перевагу ресурсам релізу для закріпленого знімка на певний момент часу. Віддавайте перевагу `raw` репозиторію для завжди-останнього.

## Внесок як агент

Контриб'ютори-агенти та автоматизація вітаються і тримаються того самого рівня перевірки, що й люди. Не редагуйте `.prop` або `index.json` вручну (вони регенеруються). Натомість пропонуйте зміни в інструментарії. Див. [CONTRIBUTING](uk-CONTRIBUTING).

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VictorGabriel7Dev. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
