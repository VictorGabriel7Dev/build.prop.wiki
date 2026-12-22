**Languages:** [English](FILE-STRUCTURE) | العربية | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](ar-FILE-STRUCTURE) · العربية · [Čeština](ar-FILE-STRUCTURE) · [Deutsch](ar-FILE-STRUCTURE) · [Español](ar-FILE-STRUCTURE) · [فارسی](ar-FILE-STRUCTURE) · [Français](ar-FILE-STRUCTURE) · [हिन्दी](ar-FILE-STRUCTURE) · [Bahasa Indonesia](ar-FILE-STRUCTURE) · [Italiano](ar-FILE-STRUCTURE) · [日本語](ar-FILE-STRUCTURE) · [한국어](ar-FILE-STRUCTURE) · [Nederlands](ar-FILE-STRUCTURE) · [Polski](ar-FILE-STRUCTURE) · [Português](ar-FILE-STRUCTURE) · [Русский](ar-FILE-STRUCTURE) · [Svenska](ar-FILE-STRUCTURE) · [ไทย](ar-FILE-STRUCTURE) · [Türkçe](ar-FILE-STRUCTURE) · [Українська](ar-FILE-STRUCTURE) · [Tiếng Việt](ar-FILE-STRUCTURE) · [中文](ar-FILE-STRUCTURE)

---

# بنية الملفات

كيفية تنظيم المجموعة والمستودع.

## المستوى الأعلى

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

## أدلة البيانات

لكل جهاز دليل واحد مُسمّى باسمه الرمزي (مثل `akita/` و`husky/`). وبداخله ملفات `.prop` لأحدث إصدارات كل قناة:

- `<codename>_<incremental>.prop`، stable
- `<codename>_beta_<incremental>.prop`، beta
- `<codename>_canary_<incremental>.prop`، canary

يُحتفظ بالإصدارات الأخيرة لكل قناة (الأرشيف يتراكم). راجع [DATA-FORMAT](ar-DATA-FORMAT) لمعرفة ما يحتويه ملف `.prop`.

## سلسلة الأدوات

تستخرج السكربتات ملف `.prop` من صور Google الرسمية، قسم payload واحداً في كل مرة (ذاكرة منخفضة)، وتتعامل مع صور EROFS وext4 وsparse وboot/init_boot. يثبِّت `requirements.sh` التبعيات. ويجلب `download_latest_ota_build.sh` صورة. وينتج `extract_images.sh` ملف `.prop`. ويُعيد `gen_index.py` بناء `index.json`. يعمل خط الأنابيب تلقائياً في `.github/workflows/build.yml`.

## التوثيق

`docs/` هو مصدر الحقيقة للويكي: تقع الصفحات الإنجليزية في `docs/*.md`، وترجماتها في `docs/<lang>/`، وتُولَّد ترويسة التنقل بالإضافة إلى تذييل العزو بواسطة `.github/scripts/gen-doc-nav.py`. يُنتَج الويكي من `docs/` بواسطة `.github/scripts/gen_wiki.sh`، ويُبقى متزامناً بواسطة `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VictorGabriel7Dev. التصحيحات والتحسينات مرحّب بها، راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
