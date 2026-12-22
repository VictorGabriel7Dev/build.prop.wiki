**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | Türkçe | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](tr-FILE-STRUCTURE) · [العربية](tr-FILE-STRUCTURE) · [Čeština](tr-FILE-STRUCTURE) · [Deutsch](tr-FILE-STRUCTURE) · [Español](tr-FILE-STRUCTURE) · [فارسی](tr-FILE-STRUCTURE) · [Français](tr-FILE-STRUCTURE) · [हिन्दी](tr-FILE-STRUCTURE) · [Bahasa Indonesia](tr-FILE-STRUCTURE) · [Italiano](tr-FILE-STRUCTURE) · [日本語](tr-FILE-STRUCTURE) · [한국어](tr-FILE-STRUCTURE) · [Nederlands](tr-FILE-STRUCTURE) · [Polski](tr-FILE-STRUCTURE) · [Português](tr-FILE-STRUCTURE) · [Русский](tr-FILE-STRUCTURE) · [Svenska](tr-FILE-STRUCTURE) · [ไทย](tr-FILE-STRUCTURE) · Türkçe · [Українська](tr-FILE-STRUCTURE) · [Tiếng Việt](tr-FILE-STRUCTURE) · [中文](tr-FILE-STRUCTURE)

---

# Dosya yapısı

Külliyatın ve deponun nasıl düzenlendiği.

## Üst düzey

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

## Veri dizinleri

Her cihazın, kod adıyla adlandırılmış bir dizini vardır (ör. `akita/`, `husky/`). İçinde, her kanalın son derlemeleri için `.prop` dosyaları bulunur:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Her kanalın son derlemeleri saklanır (arşiv birikir). Bir `.prop` dosyasının ne içerdiği için [DATA-FORMAT](tr-DATA-FORMAT) dosyasına bakın.

## Araç zinciri

Betikler, Google'ın resmi imajlarından bir `.prop` dosyasını her seferinde bir payload bölümü olarak çıkarır (düşük bellek). EROFS, ext4, sparse ve boot/init_boot imajlarını işler. `requirements.sh` bağımlılıkları kurar. `download_latest_ota_build.sh` bir imaj getirir. `extract_images.sh` `.prop` dosyasını üretir. `gen_index.py`, `index.json` dosyasını yeniden oluşturur. Ardışık düzen `.github/workflows/build.yml` içinde otomatik olarak çalışır.

## Belgeler

`docs/`, Wiki için doğruluk kaynağıdır: İngilizce sayfalar `docs/*.md` içinde, çevirileri `docs/<lang>/` içinde yer alır ve navigasyon başlığı ile atıf alt bilgisi `.github/scripts/gen-doc-nav.py` tarafından oluşturulur. Wiki, `docs/` içinden `.github/scripts/gen_wiki.sh` tarafından üretilir ve `.github/workflows/wiki-sync.yml` tarafından senkronize tutulur.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VictorGabriel7Dev tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
