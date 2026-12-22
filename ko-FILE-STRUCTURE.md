**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | 한국어 | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](ko-FILE-STRUCTURE) · [العربية](ko-FILE-STRUCTURE) · [Čeština](ko-FILE-STRUCTURE) · [Deutsch](ko-FILE-STRUCTURE) · [Español](ko-FILE-STRUCTURE) · [فارسی](ko-FILE-STRUCTURE) · [Français](ko-FILE-STRUCTURE) · [हिन्दी](ko-FILE-STRUCTURE) · [Bahasa Indonesia](ko-FILE-STRUCTURE) · [Italiano](ko-FILE-STRUCTURE) · [日本語](ko-FILE-STRUCTURE) · 한국어 · [Nederlands](ko-FILE-STRUCTURE) · [Polski](ko-FILE-STRUCTURE) · [Português](ko-FILE-STRUCTURE) · [Русский](ko-FILE-STRUCTURE) · [Svenska](ko-FILE-STRUCTURE) · [ไทย](ko-FILE-STRUCTURE) · [Türkçe](ko-FILE-STRUCTURE) · [Українська](ko-FILE-STRUCTURE) · [Tiếng Việt](ko-FILE-STRUCTURE) · [中文](ko-FILE-STRUCTURE)

---

# 파일 구조

코퍼스와 저장소가 어떻게 구성되어 있는지.

## 최상위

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

## 데이터 디렉터리

각 기기는 코드네임으로 이름 붙은 하나의 디렉터리를 가집니다(예: `akita/`, `husky/`). 그 안에는 각 채널의 최근 빌드에 대한 `.prop` 파일이 들어 있습니다:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

각 채널의 최근 빌드가 보관됩니다(아카이브는 누적됩니다). `.prop`에 무엇이 들어 있는지는 [DATA-FORMAT](ko-DATA-FORMAT)를 참조하세요.

## 툴체인

스크립트는 Google 공식 이미지에서 `.prop`을 추출하며, payload 파티션을 한 번에 하나씩(낮은 메모리) 처리하고 EROFS, ext4, sparse 및 boot/init_boot 이미지를 다룹니다. `requirements.sh`는 의존성을 설치하고, `download_latest_ota_build.sh`는 이미지를 가져오며, `extract_images.sh`는 `.prop`을 생성합니다. `gen_index.py`는 `index.json`을 다시 빌드합니다. 이 파이프라인은 `.github/workflows/build.yml`에서 자동으로 실행됩니다.

## 문서

`docs/`는 Wiki의 신뢰 원천입니다: 영어 페이지는 `docs/*.md`에, 번역본은 `docs/<lang>/`에 있으며, 내비게이션 헤더와 어트리뷰션 푸터는 `.github/scripts/gen-doc-nav.py`가 생성합니다. Wiki는 `.github/scripts/gen_wiki.sh`가 `docs/`로부터 생성하고 `.github/workflows/wiki-sync.yml`이 동기화를 유지합니다.

<!-- doc-footer -->

---

> _이 문서는 Claude (Anthropic)로 생성되었으며 VictorGabriel7Dev이 유지 관리합니다. 수정 및 개선을 환영합니다. [CONTRIBUTING.md](ko-CONTRIBUTING)를 참조하세요._
