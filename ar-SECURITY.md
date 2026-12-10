**Languages:** [English](SECURITY) | العربية | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](ar-SECURITY) · العربية · [Čeština](ar-SECURITY) · [Deutsch](ar-SECURITY) · [Español](ar-SECURITY) · [فارسی](ar-SECURITY) · [Français](ar-SECURITY) · [हिन्दी](ar-SECURITY) · [Bahasa Indonesia](ar-SECURITY) · [Italiano](ar-SECURITY) · [日本語](ar-SECURITY) · [한국어](ar-SECURITY) · [Nederlands](ar-SECURITY) · [Polski](ar-SECURITY) · [Português](ar-SECURITY) · [Русский](ar-SECURITY) · [Svenska](ar-SECURITY) · [ไทย](ar-SECURITY) · [Türkçe](ar-SECURITY) · [Українська](ar-SECURITY) · [Tiếng Việt](ar-SECURITY) · [中文](ar-SECURITY)

---

# سياسة الأمان

## النطاق

**Pixel Prop Builder** أرشيف لبيانات **عامة**، أي خصائص `build.prop` التي تنشرها Google في صور factory وOTA الرسمية، بالإضافة إلى سلسلة الأدوات التي تستخرجها. لا يحتوي المستودع على أي أسرار أو بيانات اعتماد أو بيانات خاصة، وتحتوي ملفات `.prop` على خصائص أجهزة متاحة للعموم فقط.

لذلك تقتصر المشكلات ذات الصلة بالأمان على **سلسلة الأدوات** (سكربتات الاستخراج وسير العمل)، على سبيل المثال:

- تبعية أو خطوة معالجة صور قد تُشغِّل شِفرة غير موثوقة أثناء الاستخراج؛
- سوء إعداد لسير العمل قد يُسرِّب رمزاً (token) أو ينشر شيئاً غير مقصود؛
- شأن متعلق بسلسلة التوريد في `requirements.sh` أو الوحدات الفرعية (submodules).

## الإبلاغ

يُرجى الإبلاغ بشكل خاص بدلاً من فتح issue عام:

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

أدرِج ما وجدته، وكيفية إعادة إنتاجه، والأثر. ستتلقى إشعاراً بالاستلام، وبعد المعالجة، عزواً في سجل التغييرات (changelog) إن رغبت.

## خارج النطاق

- محتوى بيانات `.prop` نفسها (فهي بيانات Google عامة).
- الأجهزة المفقودة أو القديمة، فذلك issue عادي وليس تقرير أمان.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VictorGabriel7Dev. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
