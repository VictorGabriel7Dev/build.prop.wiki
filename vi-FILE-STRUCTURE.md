**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | Tiếng Việt | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](vi-FILE-STRUCTURE) · [العربية](vi-FILE-STRUCTURE) · [Čeština](vi-FILE-STRUCTURE) · [Deutsch](vi-FILE-STRUCTURE) · [Español](vi-FILE-STRUCTURE) · [فارسی](vi-FILE-STRUCTURE) · [Français](vi-FILE-STRUCTURE) · [हिन्दी](vi-FILE-STRUCTURE) · [Bahasa Indonesia](vi-FILE-STRUCTURE) · [Italiano](vi-FILE-STRUCTURE) · [日本語](vi-FILE-STRUCTURE) · [한국어](vi-FILE-STRUCTURE) · [Nederlands](vi-FILE-STRUCTURE) · [Polski](vi-FILE-STRUCTURE) · [Português](vi-FILE-STRUCTURE) · [Русский](vi-FILE-STRUCTURE) · [Svenska](vi-FILE-STRUCTURE) · [ไทย](vi-FILE-STRUCTURE) · [Türkçe](vi-FILE-STRUCTURE) · [Українська](vi-FILE-STRUCTURE) · Tiếng Việt · [中文](vi-FILE-STRUCTURE)

---

# Cấu trúc tệp

Cách corpus và kho được bố trí.

## Cấp cao nhất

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

## Các thư mục dữ liệu

Mỗi thiết bị có một thư mục được đặt tên theo codename của nó (ví dụ `akita/`, `husky/`). Bên trong là các tệp `.prop` cho các bản build gần nhất của mỗi kênh:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Các bản build gần đây của mỗi kênh được giữ lại (kho lưu trữ tích lũy dần). Xem [DATA-FORMAT](vi-DATA-FORMAT) để biết một `.prop` chứa những gì.

## Chuỗi công cụ

Các script trích xuất một `.prop` từ các ảnh chính thức của Google, mỗi lần một phân vùng payload (ít bộ nhớ), xử lý các ảnh EROFS, ext4, sparse và boot/init_boot. `requirements.sh` cài đặt các phụ thuộc. `download_latest_ota_build.sh` lấy một ảnh. `extract_images.sh` tạo ra `.prop`. `gen_index.py` dựng lại `index.json`. Pipeline chạy tự động trong `.github/workflows/build.yml`.

## Tài liệu

`docs/` là nguồn của sự thật cho Wiki: các trang tiếng Anh nằm tại `docs/*.md`, các bản dịch của chúng tại `docs/<lang>/`, và tiêu đề điều hướng cộng với footer ghi nhận được tạo bởi `.github/scripts/gen-doc-nav.py`. Wiki được tạo từ `docs/` bởi `.github/scripts/gen_wiki.sh` và được giữ đồng bộ bởi `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Tài liệu này được tạo bằng Claude (Anthropic) và được duy trì bởi VictorGabriel7Dev. Chúng tôi hoan nghênh các chỉnh sửa và cải tiến, xem [CONTRIBUTING.md](vi-CONTRIBUTING)._
