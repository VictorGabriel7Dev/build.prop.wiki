**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | 中文

---

<!--
  ======================================================================
   PIXEL PROP BUILDER  ::  browsable, auto-updated archive of real Pixel build.prop data
   Straight from Google's official factory and OTA images - full, all partitions, with vbmeta.digest.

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

> **Languages:** [English](zh-AI-AGENTS) · [العربية](zh-AI-AGENTS) · [Čeština](zh-AI-AGENTS) · [Deutsch](zh-AI-AGENTS) · [Español](zh-AI-AGENTS) · [فارسی](zh-AI-AGENTS) · [Français](zh-AI-AGENTS) · [हिन्दी](zh-AI-AGENTS) · [Bahasa Indonesia](zh-AI-AGENTS) · [Italiano](zh-AI-AGENTS) · [日本語](zh-AI-AGENTS) · [한국어](zh-AI-AGENTS) · [Nederlands](zh-AI-AGENTS) · [Polski](zh-AI-AGENTS) · [Português](zh-AI-AGENTS) · [Русский](zh-AI-AGENTS) · [Svenska](zh-AI-AGENTS) · [ไทย](zh-AI-AGENTS) · [Türkçe](zh-AI-AGENTS) · [Українська](zh-AI-AGENTS) · [Tiếng Việt](zh-AI-AGENTS) · 中文

---

# AI 智能体

本语料库的构建目标是供程序和智能体使用，而不仅仅是供人阅读。本页就是数据契约。

## 你会得到什么

- **`index.json`**（位于仓库根目录）：一份机器可读的清单，将每台设备映射到它的各个渠道，每个渠道附带其最近的构建以及最新构建的指纹字段。这是入口点，先读它。
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**：某一确切设备和构建的完整、合并后的 `build.prop`。纯 `key=value` 行，每个属性一行。
- **带日期的发布**（标记为 `build-YYYYMMDD`）：每个 `.prop` 单独附上，外加 `index.json`。关注发布即可在每一波更新时收到通知。

## `index.json` 结构

`devices` 将每个代号映射到它的硬件元数据（`model`、`soc`、`first_api_level`）和一个 `channels` 映射。每个渠道（`release`、`beta`、`canary`）携带其最新构建的字段，外加一个按从新到旧排列、包含最近构建的 `builds` 列表：

```json
{
  "generated": "2026-12-15T05:59:47Z",
  "devices": {
    "akita": {
      "model": "Pixel 8a",
      "soc": "Google Tensor G3",
      "first_api_level": 34,
      "channels": {
        "release": {
          "latest": "akita/akita_16937301.prop",
          "build": "CP4A.261205.008.B2",
          "incremental": "16937301",
          "security_patch": "2026-12-05",
          "android": "17",
          "vbmeta_digest": "<sha256 hex>",
          "source": "ci",
          "builds": [
            {
              "prop": "akita/akita_16937301.prop",
              "build": "CP4A.261205.008.B2",
              "incremental": "16937301",
              "security_patch": "2026-12-05",
              "android": "17",
              "vbmeta_digest": "<sha256 hex>"
            }
          ]
        }
      }
    }
  }
}
```

字段名是稳定的。随时间推移可能会新增字段，但现有字段不会被重命名。请使用 `latest` 字段（或任意 `builds[].prop`）来定位 `.prop`，不要手工重建路径。

## `.prop` 结构

每个 `.prop` 都是该构建的**完整**属性集合，跨**所有分区**（system、system_ext、product、vendor、odm 以及 `_dlkm` 镜像）合并而成，外加 verified boot 哈希 `ro.boot.vbmeta.digest`。它是一个纯属性文件：`key=value`，每行一个，注释以 `#` 开头。把它作为标准的 Android `build.prop` 来解析。

## 如何使用

1. 获取 `index.json`（从仓库 raw 获取，或从最新发布资源获取）。
2. 选择你需要的设备和渠道，读取它的 `file`。
3. 获取那个 `.prop`（从仓库 raw 获取，或对应的发布资源）。
4. 解析 `key=value` 行，忽略注释行。

如需固定的、某一时间点的快照，优先使用发布资源。如需始终最新的内容，优先使用仓库 `raw`。

## 作为智能体贡献

欢迎智能体和自动化贡献者参与，其审核标准与人类相同。不要手工编辑 `.prop` 或 `index.json`（它们会被重新生成）。请改为提出工具链变更。参见 [CONTRIBUTING](zh-CONTRIBUTING)。

<!-- doc-footer -->

---

> _本文档由 Claude (Anthropic) 生成，并由 VictorGabriel7Dev 维护。欢迎修正和改进，请参阅 [CONTRIBUTING.md](zh-CONTRIBUTING)。_
