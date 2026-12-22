**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | Čeština | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](cs-FILE-STRUCTURE) · [العربية](cs-FILE-STRUCTURE) · Čeština · [Deutsch](cs-FILE-STRUCTURE) · [Español](cs-FILE-STRUCTURE) · [فارسی](cs-FILE-STRUCTURE) · [Français](cs-FILE-STRUCTURE) · [हिन्दी](cs-FILE-STRUCTURE) · [Bahasa Indonesia](cs-FILE-STRUCTURE) · [Italiano](cs-FILE-STRUCTURE) · [日本語](cs-FILE-STRUCTURE) · [한국어](cs-FILE-STRUCTURE) · [Nederlands](cs-FILE-STRUCTURE) · [Polski](cs-FILE-STRUCTURE) · [Português](cs-FILE-STRUCTURE) · [Русский](cs-FILE-STRUCTURE) · [Svenska](cs-FILE-STRUCTURE) · [ไทย](cs-FILE-STRUCTURE) · [Türkçe](cs-FILE-STRUCTURE) · [Українська](cs-FILE-STRUCTURE) · [Tiếng Việt](cs-FILE-STRUCTURE) · [中文](cs-FILE-STRUCTURE)

---

# Struktura souborů

Jak jsou korpus a repozitář uspořádány.

## Nejvyšší úroveň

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

## Datové adresáře

Každé zařízení má jeden adresář pojmenovaný podle svého kódového názvu (např. `akita/`, `husky/`). Uvnitř jsou soubory `.prop` pro poslední sestavení každého kanálu:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Uchovávají se nedávná sestavení každého kanálu (archiv se hromadí). Viz [DATA-FORMAT](cs-DATA-FORMAT) ohledně toho, co `.prop` obsahuje.

## Sada nástrojů

Skripty extrahují `.prop` z oficiálních obrazů Googlu, jeden oddíl payloadu po druhém (nízká spotřeba paměti), a zpracovávají obrazy EROFS, ext4, sparse a boot/init_boot. `requirements.sh` nainstaluje závislosti. `download_latest_ota_build.sh` stáhne obraz. `extract_images.sh` vytvoří `.prop`. `gen_index.py` znovu sestaví `index.json`. Pipeline běží automaticky v `.github/workflows/build.yml`.

## Dokumentace

`docs/` je zdrojem pravdy pro Wiki: anglické stránky žijí v `docs/*.md`, jejich překlady v `docs/<lang>/` a navigační hlavičku plus atribuční patičku generuje `.github/scripts/gen-doc-nav.py`. Wiki je vytvořena z `docs/` pomocí `.github/scripts/gen_wiki.sh` a udržována v synchronizaci přes `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VictorGabriel7Dev. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
