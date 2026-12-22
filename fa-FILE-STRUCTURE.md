**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | فارسی | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](fa-FILE-STRUCTURE) · [العربية](fa-FILE-STRUCTURE) · [Čeština](fa-FILE-STRUCTURE) · [Deutsch](fa-FILE-STRUCTURE) · [Español](fa-FILE-STRUCTURE) · فارسی · [Français](fa-FILE-STRUCTURE) · [हिन्दी](fa-FILE-STRUCTURE) · [Bahasa Indonesia](fa-FILE-STRUCTURE) · [Italiano](fa-FILE-STRUCTURE) · [日本語](fa-FILE-STRUCTURE) · [한국어](fa-FILE-STRUCTURE) · [Nederlands](fa-FILE-STRUCTURE) · [Polski](fa-FILE-STRUCTURE) · [Português](fa-FILE-STRUCTURE) · [Русский](fa-FILE-STRUCTURE) · [Svenska](fa-FILE-STRUCTURE) · [ไทย](fa-FILE-STRUCTURE) · [Türkçe](fa-FILE-STRUCTURE) · [Українська](fa-FILE-STRUCTURE) · [Tiếng Việt](fa-FILE-STRUCTURE) · [中文](fa-FILE-STRUCTURE)

---

# ساختار فایل

نحوه‌ی چیدمان مجموعه و مخزن.

## سطح بالا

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

## دایرکتوری‌های داده

هر دستگاه یک دایرکتوری دارد که با نام‌رمز آن نام‌گذاری شده است (مثلاً `akita/`، `husky/`). درون آن، فایل‌های `.prop` برای آخرین build‌های هر کانال قرار دارند:

- `<codename>_<incremental>.prop`، stable
- `<codename>_beta_<incremental>.prop`، beta
- `<codename>_canary_<incremental>.prop`، canary

build‌های اخیر هر کانال نگه‌داری می‌شوند (آرشیو انباشته می‌شود). برای اینکه یک `.prop` شامل چه چیزی است [DATA-FORMAT](fa-DATA-FORMAT) را ببینید.

## زنجیره‌ی ابزار

اسکریپت‌ها یک `.prop` را از ایمیج‌های رسمی گوگل استخراج می‌کنند، هر بار یک پارتیشن payload (مصرف حافظه‌ی کم)، و ایمیج‌های EROFS، ext4، sparse و boot/init_boot را مدیریت می‌کنند. `requirements.sh` وابستگی‌ها را نصب می‌کند. `download_latest_ota_build.sh` یک ایمیج را دریافت می‌کند. `extract_images.sh` فایل `.prop` را تولید می‌کند. `gen_index.py` فایل `index.json` را بازسازی می‌کند. این خط‌لوله به‌صورت خودکار در `.github/workflows/build.yml` اجرا می‌شود.

## مستندات

`docs/` منبع حقیقت برای ویکی است: صفحات انگلیسی در `docs/*.md` قرار دارند، ترجمه‌های آن‌ها در `docs/<lang>/`، و سرآیند ناوبری به‌همراه پاورقی انتساب توسط `.github/scripts/gen-doc-nav.py` تولید می‌شوند. ویکی از `docs/` توسط `.github/scripts/gen_wiki.sh` تولید و توسط `.github/workflows/wiki-sync.yml` هم‌گام نگه داشته می‌شود.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VictorGabriel7Dev نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است، به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
