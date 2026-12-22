**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | हिन्दी | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](hi-FILE-STRUCTURE) · [العربية](hi-FILE-STRUCTURE) · [Čeština](hi-FILE-STRUCTURE) · [Deutsch](hi-FILE-STRUCTURE) · [Español](hi-FILE-STRUCTURE) · [فارسی](hi-FILE-STRUCTURE) · [Français](hi-FILE-STRUCTURE) · हिन्दी · [Bahasa Indonesia](hi-FILE-STRUCTURE) · [Italiano](hi-FILE-STRUCTURE) · [日本語](hi-FILE-STRUCTURE) · [한국어](hi-FILE-STRUCTURE) · [Nederlands](hi-FILE-STRUCTURE) · [Polski](hi-FILE-STRUCTURE) · [Português](hi-FILE-STRUCTURE) · [Русский](hi-FILE-STRUCTURE) · [Svenska](hi-FILE-STRUCTURE) · [ไทย](hi-FILE-STRUCTURE) · [Türkçe](hi-FILE-STRUCTURE) · [Українська](hi-FILE-STRUCTURE) · [Tiếng Việt](hi-FILE-STRUCTURE) · [中文](hi-FILE-STRUCTURE)

---

# फ़ाइल संरचना

कॉर्पस और रिपॉज़िटरी किस तरह व्यवस्थित हैं।

## शीर्ष स्तर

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

## डेटा डायरेक्टरियाँ

प्रत्येक डिवाइस की एक डायरेक्टरी होती है जिसका नाम उसके codename पर होता है (जैसे `akita/`, `husky/`)। अंदर प्रत्येक channel के अंतिम builds के लिए `.prop` फ़ाइलें होती हैं:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

प्रत्येक channel के हाल के builds रखे जाते हैं (archive बढ़ता जाता है)। `.prop` में क्या होता है इसके लिए [DATA-FORMAT](hi-DATA-FORMAT) देखें।

## Toolchain

स्क्रिप्ट Google की आधिकारिक इमेज से एक `.prop` निकालती हैं, एक बार में एक payload पार्टीशन (कम मेमोरी), EROFS, ext4, sparse और boot/init_boot इमेज को संभालते हुए। `requirements.sh` निर्भरताएँ स्थापित करता है। `download_latest_ota_build.sh` एक इमेज प्राप्त करता है। `extract_images.sh` `.prop` बनाता है। `gen_index.py` `index.json` को फिर से बनाता है। पाइपलाइन `.github/workflows/build.yml` में स्वचालित रूप से चलती है।

## दस्तावेज़ीकरण

`docs/` Wiki के लिए सत्य का स्रोत है: अंग्रेज़ी पृष्ठ `docs/*.md` पर रहते हैं, उनके अनुवाद `docs/<lang>/` पर, और नेविगेशन हेडर तथा attribution फ़ुटर `.github/scripts/gen-doc-nav.py` द्वारा उत्पन्न किए जाते हैं। Wiki को `docs/` से `.github/scripts/gen_wiki.sh` द्वारा बनाया जाता है और `.github/workflows/wiki-sync.yml` द्वारा सिंक में रखा जाता है।

<!-- doc-footer -->

---

> _यह दस्तावेज़ Claude (Anthropic) से तैयार किया गया है और इसे VictorGabriel7Dev द्वारा अनुरक्षित किया जाता है। सुधार और संशोधन का स्वागत है, देखें [CONTRIBUTING.md](hi-CONTRIBUTING)।_
