**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | Svenska | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](sv-FILE-STRUCTURE) · [العربية](sv-FILE-STRUCTURE) · [Čeština](sv-FILE-STRUCTURE) · [Deutsch](sv-FILE-STRUCTURE) · [Español](sv-FILE-STRUCTURE) · [فارسی](sv-FILE-STRUCTURE) · [Français](sv-FILE-STRUCTURE) · [हिन्दी](sv-FILE-STRUCTURE) · [Bahasa Indonesia](sv-FILE-STRUCTURE) · [Italiano](sv-FILE-STRUCTURE) · [日本語](sv-FILE-STRUCTURE) · [한국어](sv-FILE-STRUCTURE) · [Nederlands](sv-FILE-STRUCTURE) · [Polski](sv-FILE-STRUCTURE) · [Português](sv-FILE-STRUCTURE) · [Русский](sv-FILE-STRUCTURE) · Svenska · [ไทย](sv-FILE-STRUCTURE) · [Türkçe](sv-FILE-STRUCTURE) · [Українська](sv-FILE-STRUCTURE) · [Tiếng Việt](sv-FILE-STRUCTURE) · [中文](sv-FILE-STRUCTURE)

---

# Filstruktur

Hur korpusen och förvaret är upplagda.

## Översta nivån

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

## Datakatalogerna

Varje enhet har en katalog namngiven efter sitt kodnamn (t.ex. `akita/`, `husky/`). Inuti finns `.prop`-filerna för de senaste byggena av varje kanal:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

De senaste byggena för varje kanal behålls (arkivet växer). Se [DATA-FORMAT](sv-DATA-FORMAT) för vad en `.prop` innehåller.

## Verktygskedjan

Skripten extraherar en `.prop` från Googles officiella avbilder, en payload-partition i taget (lågt minnesbehov), och hanterar EROFS-, ext4-, sparse- och boot/init_boot-avbilder. `requirements.sh` installerar beroendena. `download_latest_ota_build.sh` hämtar en avbild. `extract_images.sh` producerar `.prop`. `gen_index.py` bygger om `index.json`. Pipelinen körs automatiskt i `.github/workflows/build.yml`.

## Dokumentation

`docs/` är sanningskällan för Wikin: de engelska sidorna finns i `docs/*.md`, deras översättningar i `docs/<lang>/`, och navigeringsrubriken plus attributionsfoten genereras av `.github/scripts/gen-doc-nav.py`. Wikin produceras från `docs/` av `.github/scripts/gen_wiki.sh` och hålls synkroniserad av `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VictorGabriel7Dev. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
