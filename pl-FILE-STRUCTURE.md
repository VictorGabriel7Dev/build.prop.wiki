**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | Polski | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](pl-FILE-STRUCTURE) · [العربية](pl-FILE-STRUCTURE) · [Čeština](pl-FILE-STRUCTURE) · [Deutsch](pl-FILE-STRUCTURE) · [Español](pl-FILE-STRUCTURE) · [فارسی](pl-FILE-STRUCTURE) · [Français](pl-FILE-STRUCTURE) · [हिन्दी](pl-FILE-STRUCTURE) · [Bahasa Indonesia](pl-FILE-STRUCTURE) · [Italiano](pl-FILE-STRUCTURE) · [日本語](pl-FILE-STRUCTURE) · [한국어](pl-FILE-STRUCTURE) · [Nederlands](pl-FILE-STRUCTURE) · Polski · [Português](pl-FILE-STRUCTURE) · [Русский](pl-FILE-STRUCTURE) · [Svenska](pl-FILE-STRUCTURE) · [ไทย](pl-FILE-STRUCTURE) · [Türkçe](pl-FILE-STRUCTURE) · [Українська](pl-FILE-STRUCTURE) · [Tiếng Việt](pl-FILE-STRUCTURE) · [中文](pl-FILE-STRUCTURE)

---

# Struktura plików

Jak ułożony jest korpus i repozytorium.

## Najwyższy poziom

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

## Katalogi danych

Każde urządzenie ma jeden katalog nazwany jego nazwą kodową (np. `akita/`, `husky/`). W środku znajdują się pliki `.prop` dla ostatnich kompilacji każdego kanału:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Przechowywane są najnowsze kompilacje każdego kanału (archiwum się gromadzi). Zobacz [DATA-FORMAT](pl-DATA-FORMAT), aby dowiedzieć się, co zawiera `.prop`.

## Łańcuch narzędzi

Skrypty wyodrębniają `.prop` z oficjalnych obrazów Google, po jednej partycji payload naraz (niskie zużycie pamięci), obsługując obrazy EROFS, ext4, sparse oraz boot/init_boot. `requirements.sh` instaluje zależności. `download_latest_ota_build.sh` pobiera obraz. `extract_images.sh` tworzy `.prop`. `gen_index.py` przebudowuje `index.json`. Potok działa automatycznie w `.github/workflows/build.yml`.

## Dokumentacja

`docs/` jest źródłem prawdy dla Wiki: angielskie strony znajdują się w `docs/*.md`, ich tłumaczenia w `docs/<lang>/`, a nagłówek nawigacji oraz stopka z atrybucją są generowane przez `.github/scripts/gen-doc-nav.py`. Wiki jest tworzone z `docs/` przez `.github/scripts/gen_wiki.sh` i utrzymywane w synchronizacji przez `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VictorGabriel7Dev. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
