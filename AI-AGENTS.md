**Languages:** English | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** English · [العربية](AI-AGENTS) · [Čeština](AI-AGENTS) · [Deutsch](AI-AGENTS) · [Español](AI-AGENTS) · [فارسی](AI-AGENTS) · [Français](AI-AGENTS) · [हिन्दी](AI-AGENTS) · [Bahasa Indonesia](AI-AGENTS) · [Italiano](AI-AGENTS) · [日本語](AI-AGENTS) · [한국어](AI-AGENTS) · [Nederlands](AI-AGENTS) · [Polski](AI-AGENTS) · [Português](AI-AGENTS) · [Русский](AI-AGENTS) · [Svenska](AI-AGENTS) · [ไทย](AI-AGENTS) · [Türkçe](AI-AGENTS) · [Українська](AI-AGENTS) · [Tiếng Việt](AI-AGENTS) · [中文](AI-AGENTS)

---

# AI agents

This corpus is built to be consumed by programs and agents, not only read by people. This page is the data contract.

## What you get

- **`index.json`** at the repository root: a machine-readable manifest mapping every device to its channels, each with its recent builds and the fingerprint fields of the latest. This is the entry point, read it first.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: the full, merged `build.prop` for one exact device and build. Plain `key=value` lines, one per property.
- **Dated releases** tagged `build-YYYYMMDD`: every `.prop` attached individually, plus `index.json`. Watch the releases to be notified of each wave.

## `index.json` shape

`devices` maps each codename to its hardware metadata (`model`, `soc`, `first_api_level`) and a `channels` map. Each channel (`release`, `beta`, `canary`) carries its newest build's fields plus a `builds` list of the recent builds, newest first:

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

Field names are stable. New fields may be added over time but existing ones are not renamed. Use the `latest` field (or any `builds[].prop`) to locate a `.prop`, do not reconstruct the path by hand.

## `.prop` shape

Each `.prop` is the **full** property set for that build, merged across **every partition** (system, system_ext, product, vendor, odm and the `_dlkm` images), plus the verified-boot hash `ro.boot.vbmeta.digest`. It is a plain properties file: `key=value`, one per line, comments start with `#`. Parse it as a standard Android `build.prop`.

## How to consume

1. Fetch `index.json` (raw from the repo, or from the latest release asset).
2. Pick the device and channel you need, read its `file`.
3. Fetch that `.prop` (raw from the repo, or the matching release asset).
4. Parse `key=value` lines, ignore comment lines.

Prefer the release assets for a pinned, point-in-time snapshot. Prefer the repo `raw` for always-latest.

## Contributing as an agent

Agent and automation contributors are welcome, held to the same review bar as humans. Do not hand-edit `.prop` or `index.json` (they are regenerated). Propose toolchain changes instead. See [CONTRIBUTING](CONTRIBUTING).

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VictorGabriel7Dev. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
