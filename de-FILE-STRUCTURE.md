**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | Deutsch | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](de-FILE-STRUCTURE) · [العربية](de-FILE-STRUCTURE) · [Čeština](de-FILE-STRUCTURE) · Deutsch · [Español](de-FILE-STRUCTURE) · [فارسی](de-FILE-STRUCTURE) · [Français](de-FILE-STRUCTURE) · [हिन्दी](de-FILE-STRUCTURE) · [Bahasa Indonesia](de-FILE-STRUCTURE) · [Italiano](de-FILE-STRUCTURE) · [日本語](de-FILE-STRUCTURE) · [한국어](de-FILE-STRUCTURE) · [Nederlands](de-FILE-STRUCTURE) · [Polski](de-FILE-STRUCTURE) · [Português](de-FILE-STRUCTURE) · [Русский](de-FILE-STRUCTURE) · [Svenska](de-FILE-STRUCTURE) · [ไทย](de-FILE-STRUCTURE) · [Türkçe](de-FILE-STRUCTURE) · [Українська](de-FILE-STRUCTURE) · [Tiếng Việt](de-FILE-STRUCTURE) · [中文](de-FILE-STRUCTURE)

---

# Dateistruktur

Wie der Korpus und das Repository aufgebaut sind.

## Oberste Ebene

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

## Die Datenverzeichnisse

Jedes Gerät hat ein Verzeichnis, benannt nach seinem Codenamen (z. B. `akita/`, `husky/`). Darin liegen die `.prop`-Dateien für die letzten Builds jedes Kanals:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Aktuelle Builds jedes Kanals werden aufbewahrt (das Archiv wächst). Siehe [DATA-FORMAT](de-DATA-FORMAT) für den Inhalt einer `.prop`.

## Die Toolchain

Die Skripte extrahieren eine `.prop` aus Googles offiziellen Images, eine Payload-Partition nach der anderen (geringer Speicherbedarf), und verarbeiten EROFS-, ext4-, sparse- und boot/init_boot-Images. `requirements.sh` installiert die Abhängigkeiten. `download_latest_ota_build.sh` holt ein Image. `extract_images.sh` erzeugt die `.prop`. `gen_index.py` baut `index.json` neu auf. Die Pipeline läuft automatisch in `.github/workflows/build.yml`.

## Dokumentation

`docs/` ist die Quelle der Wahrheit für das Wiki: die englischen Seiten liegen unter `docs/*.md`, ihre Übersetzungen unter `docs/<lang>/`, und der Navigationskopf plus die Attributions-Fußzeile werden von `.github/scripts/gen-doc-nav.py` generiert. Das Wiki wird aus `docs/` von `.github/scripts/gen_wiki.sh` erzeugt und von `.github/workflows/wiki-sync.yml` synchron gehalten.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VictorGabriel7Dev gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
