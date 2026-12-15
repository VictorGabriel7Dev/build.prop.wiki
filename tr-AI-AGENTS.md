**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | Türkçe | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](tr-AI-AGENTS) · [العربية](tr-AI-AGENTS) · [Čeština](tr-AI-AGENTS) · [Deutsch](tr-AI-AGENTS) · [Español](tr-AI-AGENTS) · [فارسی](tr-AI-AGENTS) · [Français](tr-AI-AGENTS) · [हिन्दी](tr-AI-AGENTS) · [Bahasa Indonesia](tr-AI-AGENTS) · [Italiano](tr-AI-AGENTS) · [日本語](tr-AI-AGENTS) · [한국어](tr-AI-AGENTS) · [Nederlands](tr-AI-AGENTS) · [Polski](tr-AI-AGENTS) · [Português](tr-AI-AGENTS) · [Русский](tr-AI-AGENTS) · [Svenska](tr-AI-AGENTS) · [ไทย](tr-AI-AGENTS) · Türkçe · [Українська](tr-AI-AGENTS) · [Tiếng Việt](tr-AI-AGENTS) · [中文](tr-AI-AGENTS)

---

# Yapay zeka ajanları

Bu külliyat, yalnızca insanlar tarafından okunmak için değil, programlar ve ajanlar tarafından tüketilmek üzere oluşturulmuştur. Bu sayfa veri sözleşmesidir.

## Ne elde edersiniz

- Depo kökünde **`index.json`**: her cihazı kanallarına eşleyen, her kanalın son derlemeleri ve en yenisinin parmak izi alanlarıyla birlikte makine tarafından okunabilir bir manifesto. Bu, giriş noktasıdır. Önce bunu okuyun.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: tam olarak bir cihaz ve derleme için tam, birleştirilmiş `build.prop`. Düz `key=value` satırları, özellik başına bir satır.
- `build-YYYYMMDD` etiketli **tarihli sürümler**: her `.prop` ayrı ayrı eklenmiş, artı `index.json`. Her dalgadan haberdar olmak için sürümleri izleyin.

## `index.json` yapısı

`devices`, her kod adını donanım meta verilerine (`model`, `soc`, `first_api_level`) ve bir `channels` eşlemesine eşler. Her kanal (`release`, `beta`, `canary`), en yeni derlemesinin alanlarını ve son derlemeleri en yeniden başlayarak içeren bir `builds` listesini taşır:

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

Alan adları kararlıdır. Zaman içinde yeni alanlar eklenebilir, ancak mevcut olanlar yeniden adlandırılmaz. Bir `.prop` dosyasını bulmak için `latest` alanını (veya herhangi bir `builds[].prop`) kullanın, yolu elle yeniden oluşturmayın.

## `.prop` yapısı

Her `.prop`, o derleme için **her bölümden** (system, system_ext, product, vendor, odm ve `_dlkm` imajları) birleştirilmiş **tam** özellik kümesidir, artı verified-boot hash'i `ro.boot.vbmeta.digest`. Düz bir özellikler dosyasıdır: `key=value`, satır başına bir tane, yorumlar `#` ile başlar. Standart bir Android `build.prop` olarak ayrıştırın.

## Nasıl tüketilir

1. `index.json` dosyasını getirin (depodan raw olarak veya en son sürüm varlığından).
2. İhtiyaç duyduğunuz cihaz ve kanalı seçin, `file` değerini okuyun.
3. O `.prop` dosyasını getirin (depodan raw olarak veya eşleşen sürüm varlığından).
4. `key=value` satırlarını ayrıştırın, yorum satırlarını yok sayın.

Sabitlenmiş, belirli bir zamandaki anlık görüntü için sürüm varlıklarını tercih edin. Her zaman en güncel için depo `raw` yolunu tercih edin.

## Ajan olarak katkıda bulunmak

Ajan ve otomasyon katkıcıları, insanlarla aynı inceleme ölçütüne tabi tutularak memnuniyetle karşılanır. `.prop` veya `index.json` dosyalarını elle düzenlemeyin (bunlar yeniden oluşturulur). Bunun yerine araç zinciri değişiklikleri önerin. Bkz. [CONTRIBUTING](tr-CONTRIBUTING).

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VictorGabriel7Dev tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
