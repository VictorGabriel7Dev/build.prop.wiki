**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | Français | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](fr-FILE-STRUCTURE) · [العربية](fr-FILE-STRUCTURE) · [Čeština](fr-FILE-STRUCTURE) · [Deutsch](fr-FILE-STRUCTURE) · [Español](fr-FILE-STRUCTURE) · [فارسی](fr-FILE-STRUCTURE) · Français · [हिन्दी](fr-FILE-STRUCTURE) · [Bahasa Indonesia](fr-FILE-STRUCTURE) · [Italiano](fr-FILE-STRUCTURE) · [日本語](fr-FILE-STRUCTURE) · [한국어](fr-FILE-STRUCTURE) · [Nederlands](fr-FILE-STRUCTURE) · [Polski](fr-FILE-STRUCTURE) · [Português](fr-FILE-STRUCTURE) · [Русский](fr-FILE-STRUCTURE) · [Svenska](fr-FILE-STRUCTURE) · [ไทย](fr-FILE-STRUCTURE) · [Türkçe](fr-FILE-STRUCTURE) · [Українська](fr-FILE-STRUCTURE) · [Tiếng Việt](fr-FILE-STRUCTURE) · [中文](fr-FILE-STRUCTURE)

---

# Structure des fichiers

Comment le corpus et le dépôt sont organisés.

## Niveau supérieur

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

## Les répertoires de données

Chaque appareil a un répertoire nommé d'après son codename (p. ex. `akita/`, `husky/`). À l'intérieur se trouvent les fichiers `.prop` des derniers builds de chaque canal :

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Les builds récents de chaque canal sont conservés (l'archive s'accumule). Voir [DATA-FORMAT](fr-DATA-FORMAT) pour ce que contient un `.prop`.

## La chaîne d'outils

Les scripts extraient un `.prop` des images officielles de Google, une partition de payload à la fois (faible consommation de mémoire), en gérant les images EROFS, ext4, sparse et boot/init_boot. `requirements.sh` installe les dépendances. `download_latest_ota_build.sh` récupère une image. `extract_images.sh` produit le `.prop`. `gen_index.py` reconstruit `index.json`. Le pipeline s'exécute automatiquement dans `.github/workflows/build.yml`.

## Documentation

`docs/` est la source de vérité pour le Wiki : les pages anglaises résident dans `docs/*.md`, leurs traductions dans `docs/<lang>/`, et l'en-tête de navigation plus le pied de page d'attribution sont générés par `.github/scripts/gen-doc-nav.py`. Le Wiki est produit à partir de `docs/` par `.github/scripts/gen_wiki.sh` et maintenu synchronisé par `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Cette documentation a été générée avec Claude (Anthropic) et est maintenue par VictorGabriel7Dev. Les corrections et améliorations sont les bienvenues, voir [CONTRIBUTING.md](fr-CONTRIBUTING)._
