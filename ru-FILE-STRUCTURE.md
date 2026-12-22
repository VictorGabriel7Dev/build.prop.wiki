**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | Русский | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](ru-FILE-STRUCTURE) · [العربية](ru-FILE-STRUCTURE) · [Čeština](ru-FILE-STRUCTURE) · [Deutsch](ru-FILE-STRUCTURE) · [Español](ru-FILE-STRUCTURE) · [فارسی](ru-FILE-STRUCTURE) · [Français](ru-FILE-STRUCTURE) · [हिन्दी](ru-FILE-STRUCTURE) · [Bahasa Indonesia](ru-FILE-STRUCTURE) · [Italiano](ru-FILE-STRUCTURE) · [日本語](ru-FILE-STRUCTURE) · [한국어](ru-FILE-STRUCTURE) · [Nederlands](ru-FILE-STRUCTURE) · [Polski](ru-FILE-STRUCTURE) · [Português](ru-FILE-STRUCTURE) · Русский · [Svenska](ru-FILE-STRUCTURE) · [ไทย](ru-FILE-STRUCTURE) · [Türkçe](ru-FILE-STRUCTURE) · [Українська](ru-FILE-STRUCTURE) · [Tiếng Việt](ru-FILE-STRUCTURE) · [中文](ru-FILE-STRUCTURE)

---

# Файловая структура

Как устроены корпус и репозиторий.

## Верхний уровень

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

## Каталоги данных

У каждого устройства есть один каталог, названный по его кодовому имени (напр. `akita/`, `husky/`). Внутри находятся файлы `.prop` для последних сборок каждого канала:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Сохраняются последние сборки каждого канала (архив накапливается). См. [DATA-FORMAT](ru-DATA-FORMAT) для того, что содержит `.prop`.

## Инструментарий

Скрипты извлекают `.prop` из официальных образов Google, по одному разделу payload за раз (низкое потребление памяти), обрабатывая образы EROFS, ext4, sparse и boot/init_boot. `requirements.sh` устанавливает зависимости. `download_latest_ota_build.sh` загружает образ. `extract_images.sh` создаёт `.prop`. `gen_index.py` перестраивает `index.json`. Конвейер запускается автоматически в `.github/workflows/build.yml`.

## Документация

`docs/` представляет собой источник истины для Wiki: английские страницы находятся в `docs/*.md`, их переводы в `docs/<lang>/`, а навигационный заголовок плюс нижний колонтитул с атрибуцией генерируются `.github/scripts/gen-doc-nav.py`. Wiki создаётся из `docs/` с помощью `.github/scripts/gen_wiki.sh` и поддерживается в синхронизации `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Эта документация создана с помощью Claude (Anthropic) и поддерживается VictorGabriel7Dev. Исправления и улучшения приветствуются, см. [CONTRIBUTING.md](ru-CONTRIBUTING)._
