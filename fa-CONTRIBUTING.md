**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | فارسی | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](fa-CONTRIBUTING) · [العربية](fa-CONTRIBUTING) · [Čeština](fa-CONTRIBUTING) · [Deutsch](fa-CONTRIBUTING) · [Español](fa-CONTRIBUTING) · فارسی · [Français](fa-CONTRIBUTING) · [हिन्दी](fa-CONTRIBUTING) · [Bahasa Indonesia](fa-CONTRIBUTING) · [Italiano](fa-CONTRIBUTING) · [日本語](fa-CONTRIBUTING) · [한국어](fa-CONTRIBUTING) · [Nederlands](fa-CONTRIBUTING) · [Polski](fa-CONTRIBUTING) · [Português](fa-CONTRIBUTING) · [Русский](fa-CONTRIBUTING) · [Svenska](fa-CONTRIBUTING) · [ไทย](fa-CONTRIBUTING) · [Türkçe](fa-CONTRIBUTING) · [Українська](fa-CONTRIBUTING) · [Tiếng Việt](fa-CONTRIBUTING) · [中文](fa-CONTRIBUTING)

---

# مشارکت

از علاقه‌ی شما به **Pixel Prop Builder** سپاسگزاریم. این مخزن یک آرشیو به‌روزرسانی‌شونده‌ی خودکار از داده‌های واقعی `build.prop` دستگاه‌های Pixel به‌همراه زنجیره‌ی ابزار کوچکی است که آن را استخراج می‌کند. مشارکت‌ها پذیرفته می‌شوند، چه از سوی افراد و چه از سوی عامل‌ها.

## این پروژه چیست

فایل‌های `.prop` و `index.json` از ایمیج‌های رسمی factory و OTA گوگل توسط اسکریپت‌های این مخزن و توسط `.github/workflows/build.yml` **تولید** می‌شوند. آن‌ها به‌صورت دستی نوشته نمی‌شوند. این خط‌لوله مجموعه را به‌صورت خودکار به‌روز نگه می‌دارد و برای هر موج یک release تاریخ‌دار (`build-YYYYMMDD`) می‌سازد.

## چگونه کمک کنید

- **دستگاهی غایب، نادرست یا کهنه است؟** یک issue با نام‌رمز دستگاه و کانال (stable/beta/canary) باز کنید. آرشیو از آنچه گوگل واقعاً منتشر می‌کند پیروی می‌کند، بنابراین یک دستگاه فقط زمانی ظاهر می‌شود که یک ایمیج در دسترس باشد.
- **زنجیره‌ی ابزار را بهبود دهید.** رفع‌ها برای `requirements.sh`، `download_latest_ota_build.sh`، `extract_images.sh`، `build_props.sh`، `collect_prop.sh`، `pixel_fullprop.py`، `pixel_factory.py` یا `gen_index.py` پذیرفته می‌شوند: پوشش بهتر مدیران بسته، مدیریت مقاوم‌تر ایمیج، خطاهای روشن‌تر.
- **ترجمه‌ها.** README در ۲۲ زبان و مستندات در `docs/<lang>/` عرضه می‌شوند. یک ترجمه را وفادار به منبع انگلیسی نگه دارید و مقصد لینک‌ها، کد یا مسیرها را دست نزنید.

## قواعد

- **فایل‌های `.prop` یا `index.json` را به‌صورت دستی ویرایش نکنید.** آن‌ها بازتولید می‌شوند. یک ویرایش دستی در موج بعدی بازنویسی می‌شود. در عوض استخراج‌کننده را اصلاح کنید.
- **انگلیسی** برای کد، کامنت‌ها و پیام‌های کامیت.
- استخراج را **کم‌حافظه و قطعی** نگه دارید (هر بار یک پارتیشن)، همان‌طور که اسکریپت‌ها هم‌اکنون کار می‌کنند.
- پیش از باز کردن یک PR، برای تأیید یک تغییر در زنجیره‌ی ابزار، `./requirements.sh` و سپس استخراج را به‌صورت محلی اجرا کنید.

## هوش مصنوعی و عامل‌ها

مشارکت‌کنندگان عامل پذیرفته می‌شوند و به همان معیار بازبینیِ انسان‌ها پایبندند. `index.json` یک قرارداد قابل‌خواندن توسط ماشین است و هر `.prop` یک فایل ساده‌ی کلید/مقدار است. برای قرارداد داده [`docs/AI-AGENTS.md`](fa-AI-AGENTS) را ببینید.

## مجوز

با مشارکت، شما می‌پذیرید که مشارکت‌تان تحت **GNU GPL-3.0-or-later** پروژه مجوز داده می‌شود.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VictorGabriel7Dev نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است، به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
