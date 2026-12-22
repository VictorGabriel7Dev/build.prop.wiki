**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | Українська | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](uk-FILE-STRUCTURE) · [العربية](uk-FILE-STRUCTURE) · [Čeština](uk-FILE-STRUCTURE) · [Deutsch](uk-FILE-STRUCTURE) · [Español](uk-FILE-STRUCTURE) · [فارسی](uk-FILE-STRUCTURE) · [Français](uk-FILE-STRUCTURE) · [हिन्दी](uk-FILE-STRUCTURE) · [Bahasa Indonesia](uk-FILE-STRUCTURE) · [Italiano](uk-FILE-STRUCTURE) · [日本語](uk-FILE-STRUCTURE) · [한국어](uk-FILE-STRUCTURE) · [Nederlands](uk-FILE-STRUCTURE) · [Polski](uk-FILE-STRUCTURE) · [Português](uk-FILE-STRUCTURE) · [Русский](uk-FILE-STRUCTURE) · [Svenska](uk-FILE-STRUCTURE) · [ไทย](uk-FILE-STRUCTURE) · [Türkçe](uk-FILE-STRUCTURE) · Українська · [Tiếng Việt](uk-FILE-STRUCTURE) · [中文](uk-FILE-STRUCTURE)

---

# Файлова структура

Як організовано корпус і репозиторій.

## Верхній рівень

```
build.prop/
├── <codename>/                 # one directory per Pixel device
│   └── <codename>[_<channel>]_<incremental>.prop  (each with a .prop.sig beside it)
├── index.json                  # machine-readable manifest (device -> channel -> latest + recent builds); index.json.sig signs it
├── keyring/                    # raw ed25519 public key for the detached .prop / index.json signatures
├── README.md + README.<lang>.md # 22 languages
├── docs/                       # documentation, mirrored to the Wiki
│   ├── AI-AGENTS.md  DATA-FORMAT.md  FILE-STRUCTURE.md
│   └── <lang>/                 # translations, one directory per language
├── CONTRIBUTING.md  SECURITY.md  CODE_OF_CONDUCT.md  CHANGELOG.md  LICENSE
├── requirements.sh             # install extraction dependencies (apt/pacman/dnf/...)
├── download_latest_ota_build.sh
├── extract_images.sh
├── build_props.sh  collect_prop.sh  util_functions.sh
├── pixel_fullprop.py  pixel_factory.py  gen_index.py
└── .github/
    ├── workflows/              # build.yml (extract+release), ci.yml, wiki-sync.yml
    └── scripts/                # gen-doc-nav.py, gen_wiki.sh, wiki.conf
```

## Каталоги даних

Кожен пристрій має один каталог, названий за його кодовим ім'ям (напр. `akita/`, `husky/`). Усередині містяться файли `.prop` для останніх складань кожного каналу:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Зберігаються останні складання кожного каналу (архів накопичується). Див. [DATA-FORMAT](uk-DATA-FORMAT) щодо того, що містить `.prop`.

## Інструментарій

Скрипти витягують `.prop` з офіційних образів Google, по одному розділу payload за раз (низьке споживання пам'яті), обробляючи образи EROFS, ext4, sparse і boot/init_boot. `requirements.sh` встановлює залежності. `download_latest_ota_build.sh` отримує образ. `extract_images.sh` створює `.prop`. `gen_index.py` перебудовує `index.json`. Конвеєр запускається автоматично в `.github/workflows/build.yml`.

## Документація

`docs/` є джерелом істини для Wiki: англійські сторінки знаходяться в `docs/*.md`, їхні переклади в `docs/<lang>/`, а навігаційний заголовок плюс футер з атрибуцією генеруються скриптом `.github/scripts/gen-doc-nav.py`. Wiki створюється з `docs/` скриптом `.github/scripts/gen_wiki.sh` і підтримується в синхронізації через `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VictorGabriel7Dev. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
