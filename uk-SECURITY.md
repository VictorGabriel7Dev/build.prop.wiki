**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | Українська | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](uk-SECURITY) · [العربية](uk-SECURITY) · [Čeština](uk-SECURITY) · [Deutsch](uk-SECURITY) · [Español](uk-SECURITY) · [فارسی](uk-SECURITY) · [Français](uk-SECURITY) · [हिन्दी](uk-SECURITY) · [Bahasa Indonesia](uk-SECURITY) · [Italiano](uk-SECURITY) · [日本語](uk-SECURITY) · [한국어](uk-SECURITY) · [Nederlands](uk-SECURITY) · [Polski](uk-SECURITY) · [Português](uk-SECURITY) · [Русский](uk-SECURITY) · [Svenska](uk-SECURITY) · [ไทย](uk-SECURITY) · [Türkçe](uk-SECURITY) · Українська · [Tiếng Việt](uk-SECURITY) · [中文](uk-SECURITY)

---

# Політика безпеки

## Обсяг

**Pixel Prop Builder** - це архів **публічних** даних, властивостей `build.prop`, опублікованих Google у його офіційних заводських та OTA образах, плюс інструментарій, що їх витягує. Репозиторій не містить секретів, облікових даних чи приватних даних, а файли `.prop` містять лише загальнодоступні властивості пристроїв.

Тому проблеми, пов'язані з безпекою, обмежуються **інструментарієм** (скрипти витягування та воркфлоу), наприклад:

- залежність або крок обробки образу, що міг би виконати недовірений код під час витягування;
- неправильна конфігурація воркфлоу, що могла б витекти токен або опублікувати щось непередбачене;
- занепокоєння щодо ланцюга постачання в `requirements.sh` або сабмодулі(-ях).

## Звітування

Будь ласка, повідомляйте приватно, а не відкривайте публічний issue:

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

Вкажіть, що ви знайшли, як це відтворити та який вплив. Ви отримаєте підтвердження і, після усунення, згадку в changelog, якщо забажаєте.

## Поза обсягом

- Вміст самих даних `.prop` (це публічні дані Google).
- Пристрої, яких немає або які застаріли, це звичайний issue, а не звіт про безпеку.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VictorGabriel7Dev. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
