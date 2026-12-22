**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | Italiano | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](it-FILE-STRUCTURE) · [العربية](it-FILE-STRUCTURE) · [Čeština](it-FILE-STRUCTURE) · [Deutsch](it-FILE-STRUCTURE) · [Español](it-FILE-STRUCTURE) · [فارسی](it-FILE-STRUCTURE) · [Français](it-FILE-STRUCTURE) · [हिन्दी](it-FILE-STRUCTURE) · [Bahasa Indonesia](it-FILE-STRUCTURE) · Italiano · [日本語](it-FILE-STRUCTURE) · [한국어](it-FILE-STRUCTURE) · [Nederlands](it-FILE-STRUCTURE) · [Polski](it-FILE-STRUCTURE) · [Português](it-FILE-STRUCTURE) · [Русский](it-FILE-STRUCTURE) · [Svenska](it-FILE-STRUCTURE) · [ไทย](it-FILE-STRUCTURE) · [Türkçe](it-FILE-STRUCTURE) · [Українська](it-FILE-STRUCTURE) · [Tiếng Việt](it-FILE-STRUCTURE) · [中文](it-FILE-STRUCTURE)

---

# Struttura dei file

Come sono organizzati il corpus e il repository.

## Livello superiore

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

## Le directory dei dati

Ogni dispositivo ha una directory nominata con il suo codename (es. `akita/`, `husky/`). All'interno ci sono i file `.prop` per gli ultimi build di ogni canale:

- `<codename>_<incremental>.prop` - stable
- `<codename>_beta_<incremental>.prop` - beta
- `<codename>_canary_<incremental>.prop` - canary

Vengono conservati i build recenti di ogni canale (l'archivio si accumula). Vedi [DATA-FORMAT](it-DATA-FORMAT) per cosa contiene un `.prop`.

## La toolchain

Gli script estraggono un `.prop` dalle immagini ufficiali di Google, una partizione del payload alla volta (basso consumo di memoria), gestendo immagini EROFS, ext4, sparse e boot/init_boot. `requirements.sh` installa le dipendenze. `download_latest_ota_build.sh` scarica un'immagine. `extract_images.sh` produce il `.prop`. `gen_index.py` ricostruisce `index.json`. La pipeline gira automaticamente in `.github/workflows/build.yml`.

## Documentazione

`docs/` è la fonte di verità per la Wiki: le pagine in inglese risiedono in `docs/*.md`, le loro traduzioni in `docs/<lang>/`, e l'intestazione di navigazione più il footer di attribuzione sono generati da `.github/scripts/gen-doc-nav.py`. La Wiki è prodotta da `docs/` tramite `.github/scripts/gen_wiki.sh` e mantenuta sincronizzata da `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VictorGabriel7Dev. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
