**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | فارسی | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](fa-AI-AGENTS) · [العربية](fa-AI-AGENTS) · [Čeština](fa-AI-AGENTS) · [Deutsch](fa-AI-AGENTS) · [Español](fa-AI-AGENTS) · فارسی · [Français](fa-AI-AGENTS) · [हिन्दी](fa-AI-AGENTS) · [Bahasa Indonesia](fa-AI-AGENTS) · [Italiano](fa-AI-AGENTS) · [日本語](fa-AI-AGENTS) · [한국어](fa-AI-AGENTS) · [Nederlands](fa-AI-AGENTS) · [Polski](fa-AI-AGENTS) · [Português](fa-AI-AGENTS) · [Русский](fa-AI-AGENTS) · [Svenska](fa-AI-AGENTS) · [ไทย](fa-AI-AGENTS) · [Türkçe](fa-AI-AGENTS) · [Українська](fa-AI-AGENTS) · [Tiếng Việt](fa-AI-AGENTS) · [中文](fa-AI-AGENTS)

---

# عامل‌های هوش مصنوعی

این مجموعه برای مصرف توسط برنامه‌ها و عامل‌ها ساخته شده است، نه فقط برای خواندن توسط انسان‌ها. این صفحه قرارداد داده است.

## آنچه دریافت می‌کنید

- **`index.json`** در ریشه‌ی مخزن: یک مانیفست قابل‌خواندن توسط ماشین که هر دستگاه را به کانال‌هایش و آخرین build هر کدام نگاشت می‌کند، به‌همراه فیلدهای کلیدی اثرانگشت. این نقطه‌ی ورود است، ابتدا آن را بخوانید.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: `build.prop` کامل و ادغام‌شده برای یک دستگاه و build دقیق. خطوط ساده‌ی `key=value`، یکی برای هر ویژگی.
- **release‌های تاریخ‌دار** با برچسب `build-YYYYMMDD`: هر `.prop` به‌صورت جداگانه پیوست می‌شود، به‌همراه `index.json`. برای مطلع‌شدن از هر موج، release‌ها را دنبال کنید.

## ساختار `index.json`

یک شیء JSON که با نام‌رمز دستگاه کلیدگذاری شده است. هر دستگاه کانال (`stable`/`beta`/`canary`) را به فراداده‌ی آخرین build نگاشت می‌کند:

```json
{
  "devices": ["akita", "husky", "..."],
  "akita": {
    "stable": {
      "model": "Pixel 8a",
      "soc": "...",
      "first_api_level": "34",
      "security_patch": "2026-11-05",
      "android": "16",
      "build": "BP31.250610.004",
      "incremental": "16938170",
      "vbmeta_digest": "<sha256 hex>",
      "file": "akita/akita_16938170.prop"
    }
  }
}
```

نام فیلدها پایدار است. ممکن است با گذشت زمان فیلدهای جدیدی اضافه شوند اما فیلدهای موجود تغییر نام نمی‌دهند. همیشه برای یافتن `.prop` بر اساس فیلد `file` کلیدگذاری کنید، مسیر را به‌صورت دستی بازسازی نکنید.

## ساختار `.prop`

هر `.prop` مجموعه‌ی **کامل** ویژگی‌ها برای آن build است که در **همه‌ی پارتیشن‌ها** (system، system_ext، product، vendor، odm و ایمیج‌های `_dlkm`) ادغام شده است، به‌علاوه‌ی هش verified-boot یعنی `ro.boot.vbmeta.digest`. این یک فایل ساده‌ی properties است: `key=value`، یکی در هر خط، کامنت‌ها با `#` شروع می‌شوند. آن را مانند یک `build.prop` استاندارد اندروید تجزیه کنید.

## نحوه‌ی مصرف

1. `index.json` را دریافت کنید (به‌صورت raw از مخزن، یا از دارایی آخرین release).
2. دستگاه و کانال موردنیازتان را انتخاب کنید، فیلد `file` آن را بخوانید.
3. آن `.prop` را دریافت کنید (به‌صورت raw از مخزن، یا دارایی release متناظر).
4. خطوط `key=value` را تجزیه کنید، خطوط کامنت را نادیده بگیرید.

برای یک عکس‌لحظه‌ای ثابت و مربوط به یک نقطه‌ی زمانی، دارایی‌های release را ترجیح دهید. برای همیشه-آخرین، raw مخزن را ترجیح دهید.

## مشارکت به‌عنوان یک عامل

مشارکت‌کنندگان عامل و اتوماسیون پذیرفته می‌شوند و به همان معیار بازبینیِ انسان‌ها پایبندند. `.prop` یا `index.json` را به‌صورت دستی ویرایش نکنید (آن‌ها بازتولید می‌شوند). در عوض تغییرات زنجیره‌ی ابزار را پیشنهاد دهید. [CONTRIBUTING](fa-CONTRIBUTING) را ببینید.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VictorGabriel7Dev نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است، به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
