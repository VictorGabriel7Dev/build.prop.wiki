**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | 中文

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

> **Languages:** [English](zh-FILE-STRUCTURE) · [العربية](zh-FILE-STRUCTURE) · [Čeština](zh-FILE-STRUCTURE) · [Deutsch](zh-FILE-STRUCTURE) · [Español](zh-FILE-STRUCTURE) · [فارسی](zh-FILE-STRUCTURE) · [Français](zh-FILE-STRUCTURE) · [हिन्दी](zh-FILE-STRUCTURE) · [Bahasa Indonesia](zh-FILE-STRUCTURE) · [Italiano](zh-FILE-STRUCTURE) · [日本語](zh-FILE-STRUCTURE) · [한국어](zh-FILE-STRUCTURE) · [Nederlands](zh-FILE-STRUCTURE) · [Polski](zh-FILE-STRUCTURE) · [Português](zh-FILE-STRUCTURE) · [Русский](zh-FILE-STRUCTURE) · [Svenska](zh-FILE-STRUCTURE) · [ไทย](zh-FILE-STRUCTURE) · [Türkçe](zh-FILE-STRUCTURE) · [Українська](zh-FILE-STRUCTURE) · [Tiếng Việt](zh-FILE-STRUCTURE) · 中文

---

# 文件结构

语料库和仓库的布局方式。

## 顶层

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

## 数据目录

每台设备有一个以其代号命名的目录（例如 `akita/`、`husky/`）。里面是每个渠道最近几个构建的 `.prop` 文件：

- `<codename>_<incremental>.prop`，stable
- `<codename>_beta_<incremental>.prop`，beta
- `<codename>_canary_<incremental>.prop`，canary

保留每个渠道最近的构建（归档会不断累积）。`.prop` 包含什么内容，参见 [DATA-FORMAT](zh-DATA-FORMAT) 。

## 工具链

这些脚本从 Google 官方镜像中提取 `.prop`，一次处理一个 payload 分区（低内存占用），处理 EROFS、ext4、sparse 以及 boot/init_boot 镜像。`requirements.sh` 安装依赖。`download_latest_ota_build.sh` 获取镜像。`extract_images.sh` 生成 `.prop`。`gen_index.py` 重建 `index.json`。该流水线在 `.github/workflows/build.yml` 中自动运行。

## 文档

`docs/` 是 Wiki 的事实来源：英文页面位于 `docs/*.md`，它们的翻译位于 `docs/<lang>/`，导航头部和署名页脚由 `.github/scripts/gen-doc-nav.py` 生成。Wiki 由 `.github/scripts/gen_wiki.sh` 从 `docs/` 生成，并由 `.github/workflows/wiki-sync.yml` 保持同步。

<!-- doc-footer -->

---

> _本文档由 Claude (Anthropic) 生成，并由 VictorGabriel7Dev 维护。欢迎修正和改进，请参阅 [CONTRIBUTING.md](zh-CONTRIBUTING)。_
