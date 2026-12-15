**Languages:** [English](AI-AGENTS) | العربية | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](ar-AI-AGENTS) · العربية · [Čeština](ar-AI-AGENTS) · [Deutsch](ar-AI-AGENTS) · [Español](ar-AI-AGENTS) · [فارسی](ar-AI-AGENTS) · [Français](ar-AI-AGENTS) · [हिन्दी](ar-AI-AGENTS) · [Bahasa Indonesia](ar-AI-AGENTS) · [Italiano](ar-AI-AGENTS) · [日本語](ar-AI-AGENTS) · [한국어](ar-AI-AGENTS) · [Nederlands](ar-AI-AGENTS) · [Polski](ar-AI-AGENTS) · [Português](ar-AI-AGENTS) · [Русский](ar-AI-AGENTS) · [Svenska](ar-AI-AGENTS) · [ไทย](ar-AI-AGENTS) · [Türkçe](ar-AI-AGENTS) · [Українська](ar-AI-AGENTS) · [Tiếng Việt](ar-AI-AGENTS) · [中文](ar-AI-AGENTS)

---

# وكلاء الذكاء الاصطناعي

صُمِّمت هذه المجموعة (corpus) لتستهلكها البرامج والوكلاء، لا ليقرأها البشر فحسب. هذه الصفحة هي عقد البيانات.

## ما الذي تحصل عليه

- **`index.json`** في جذر المستودع: بيان قابل للقراءة آلياً يربط كل جهاز بقنواته، كل قناة مع آخر builds لها وحقول بصمة أحدثها. هذه هي نقطة الدخول، اقرأها أولاً.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: ملف `build.prop` الكامل والمدموج لجهاز وإصدار واحد بالتحديد. أسطر `key=value` بسيطة، سطر واحد لكل خاصية.
- **الإصدارات المؤرَّخة** الموسومة بـ `build-YYYYMMDD`: كل ملف `.prop` مُرفَق على حِدة، بالإضافة إلى `index.json`. تابع الإصدارات لتُخطَر بكل موجة.

## بنية `index.json`

يربط `devices` كل اسم رمزي (codename) ببياناته الوصفية العتادية (`model` و`soc` و`first_api_level`) وبخريطة `channels`. تحمل كل قناة (`release` و`beta` و`canary`) حقول أحدث build لها بالإضافة إلى قائمة `builds` بآخر الإصدارات، الأحدث أولاً:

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

أسماء الحقول ثابتة. قد تُضاف حقول جديدة مع مرور الوقت، لكن الموجودة منها لا يُعاد تسميتها. استخدم حقل `latest` (أو أي `builds[].prop`) لتحديد موقع ملف `.prop`، ولا تُعِد بناء المسار يدوياً.

## بنية `.prop`

كل ملف `.prop` هو مجموعة الخصائص **الكاملة** لذلك الإصدار، مدموجة عبر **كل الأقسام** (system وsystem_ext وproduct وvendor وodm وصور `_dlkm`)، بالإضافة إلى قيمة تجزئة verified boot وهي `ro.boot.vbmeta.digest`. إنه ملف خصائص بسيط: `key=value`، سطر واحد لكل خاصية، وتبدأ التعليقات بـ `#`. حلِّله كملف `build.prop` قياسي في Android.

## كيفية الاستهلاك

1. اجلب `index.json` (خاماً من المستودع، أو من أصل أحدث release).
2. اختر الجهاز والقناة اللذين تحتاجهما، واقرأ حقل `file` الخاص بهما.
3. اجلب ملف `.prop` ذاك (خاماً من المستودع، أو أصل الـ release المطابق).
4. حلِّل أسطر `key=value`، وتجاهل أسطر التعليق.

فضِّل أصول الـ release للحصول على لقطة مثبَّتة في لحظة زمنية محددة، وفضِّل مسار `raw` في المستودع للحصول على الأحدث دائماً.

## المساهمة كوكيل

المساهمون من الوكلاء وأنظمة الأتمتة مُرحَّب بهم، ويخضعون لمعيار المراجعة ذاته المطبَّق على البشر. لا تُحرِّر ملفات `.prop` أو `index.json` يدوياً (فهي يُعاد توليدها). اقترح تغييرات على سلسلة الأدوات بدلاً من ذلك. راجع [CONTRIBUTING](ar-CONTRIBUTING).

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VictorGabriel7Dev. التصحيحات والتحسينات مرحّب بها، راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
