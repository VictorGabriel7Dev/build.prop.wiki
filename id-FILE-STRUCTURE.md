**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | Bahasa Indonesia | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](id-FILE-STRUCTURE) · [العربية](id-FILE-STRUCTURE) · [Čeština](id-FILE-STRUCTURE) · [Deutsch](id-FILE-STRUCTURE) · [Español](id-FILE-STRUCTURE) · [فارسی](id-FILE-STRUCTURE) · [Français](id-FILE-STRUCTURE) · [हिन्दी](id-FILE-STRUCTURE) · Bahasa Indonesia · [Italiano](id-FILE-STRUCTURE) · [日本語](id-FILE-STRUCTURE) · [한국어](id-FILE-STRUCTURE) · [Nederlands](id-FILE-STRUCTURE) · [Polski](id-FILE-STRUCTURE) · [Português](id-FILE-STRUCTURE) · [Русский](id-FILE-STRUCTURE) · [Svenska](id-FILE-STRUCTURE) · [ไทย](id-FILE-STRUCTURE) · [Türkçe](id-FILE-STRUCTURE) · [Українська](id-FILE-STRUCTURE) · [Tiếng Việt](id-FILE-STRUCTURE) · [中文](id-FILE-STRUCTURE)

---

# Struktur file

Bagaimana korpus dan repositori ditata.

## Tingkat atas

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

## Direktori data

Setiap perangkat memiliki satu direktori yang dinamai menurut codename-nya (mis. `akita/`, `husky/`). Di dalamnya ada file `.prop` untuk build terakhir dari setiap channel:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Build terbaru dari setiap channel disimpan (arsip terus bertambah). Lihat [DATA-FORMAT](id-DATA-FORMAT) untuk isi sebuah `.prop`.

## Toolchain

Skrip mengekstrak sebuah `.prop` dari image resmi Google, satu partisi payload pada satu waktu (memori rendah), menangani image EROFS, ext4, sparse dan boot/init_boot. `requirements.sh` memasang dependensi. `download_latest_ota_build.sh` mengambil sebuah image. `extract_images.sh` menghasilkan `.prop`. `gen_index.py` membangun ulang `index.json`. Pipeline berjalan otomatis di `.github/workflows/build.yml`.

## Dokumentasi

`docs/` adalah sumber kebenaran untuk Wiki: halaman bahasa Inggris berada di `docs/*.md`, terjemahannya di `docs/<lang>/`, dan header navigasi serta footer atribusi dihasilkan oleh `.github/scripts/gen-doc-nav.py`. Wiki diproduksi dari `docs/` oleh `.github/scripts/gen_wiki.sh` dan dijaga tetap sinkron oleh `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VictorGabriel7Dev. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
