**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | Русский | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](ru-AI-AGENTS) · [العربية](ru-AI-AGENTS) · [Čeština](ru-AI-AGENTS) · [Deutsch](ru-AI-AGENTS) · [Español](ru-AI-AGENTS) · [فارسی](ru-AI-AGENTS) · [Français](ru-AI-AGENTS) · [हिन्दी](ru-AI-AGENTS) · [Bahasa Indonesia](ru-AI-AGENTS) · [Italiano](ru-AI-AGENTS) · [日本語](ru-AI-AGENTS) · [한국어](ru-AI-AGENTS) · [Nederlands](ru-AI-AGENTS) · [Polski](ru-AI-AGENTS) · [Português](ru-AI-AGENTS) · Русский · [Svenska](ru-AI-AGENTS) · [ไทย](ru-AI-AGENTS) · [Türkçe](ru-AI-AGENTS) · [Українська](ru-AI-AGENTS) · [Tiếng Việt](ru-AI-AGENTS) · [中文](ru-AI-AGENTS)

---

# ИИ-агенты

Этот корпус создан для потребления программами и агентами, а не только для чтения людьми. Эта страница представляет собой контракт данных.

## Что вы получаете

- **`index.json`** в корне репозитория: машиночитаемый манифест, сопоставляющий каждое устройство с его каналами, каждый из которых содержит недавние сборки и поля отпечатка самой новой из них. Это точка входа, читайте его первым.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: полный, объединённый `build.prop` для одного конкретного устройства и сборки. Обычные строки `key=value`, по одной на свойство.
- **Датированные релизы** с тегом `build-YYYYMMDD`: каждый `.prop` прикреплён отдельно, плюс `index.json`. Следите за релизами, чтобы получать уведомления о каждой волне.

## Структура `index.json`

`devices` сопоставляет каждое кодовое имя с его аппаратными метаданными (`model`, `soc`, `first_api_level`) и картой `channels`. Каждый канал (`release`, `beta`, `canary`) несёт поля своей самой новой сборки плюс список `builds` с недавними сборками, от самой новой:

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

Имена полей стабильны. Со временем могут добавляться новые поля, но существующие не переименовываются. Используйте поле `latest` (или любое `builds[].prop`), чтобы найти `.prop`, не восстанавливайте путь вручную.

## Структура `.prop`

Каждый `.prop` представляет собой **полный** набор свойств для этой сборки, объединённый по **всем разделам** (system, system_ext, product, vendor, odm и образы `_dlkm`), плюс хеш verified boot `ro.boot.vbmeta.digest`. Это обычный файл свойств: `key=value`, по одному на строку, комментарии начинаются с `#`. Разбирайте его как стандартный Android `build.prop`.

## Как потреблять

1. Получите `index.json` (raw из репозитория или из ресурса последнего релиза).
2. Выберите нужные устройство и канал, прочитайте его `file`.
3. Получите этот `.prop` (raw из репозитория или соответствующий ресурс релиза).
4. Разберите строки `key=value`, игнорируйте строки комментариев.

Предпочитайте ресурсы релиза для закреплённого снимка на определённый момент времени. Предпочитайте `raw` из репозитория для всегда актуальной версии.

## Участие в качестве агента

Участники-агенты и авторы автоматизации приветствуются и оцениваются по той же планке проверки, что и люди. Не редактируйте вручную `.prop` или `index.json` (они регенерируются). Вместо этого предлагайте изменения в инструментарии. См. [CONTRIBUTING](ru-CONTRIBUTING).

<!-- doc-footer -->

---

> _Эта документация создана с помощью Claude (Anthropic) и поддерживается VictorGabriel7Dev. Исправления и улучшения приветствуются, см. [CONTRIBUTING.md](ru-CONTRIBUTING)._
