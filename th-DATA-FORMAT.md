**Languages:** [English](DATA-FORMAT) | [العربية](ar-DATA-FORMAT) | [Čeština](cs-DATA-FORMAT) | [Deutsch](de-DATA-FORMAT) | [Español](es-DATA-FORMAT) | [فارسی](fa-DATA-FORMAT) | [Français](fr-DATA-FORMAT) | [हिन्दी](hi-DATA-FORMAT) | [Bahasa Indonesia](id-DATA-FORMAT) | [Italiano](it-DATA-FORMAT) | [日本語](ja-DATA-FORMAT) | [한국어](ko-DATA-FORMAT) | [Nederlands](nl-DATA-FORMAT) | [Polski](pl-DATA-FORMAT) | [Português](pt-DATA-FORMAT) | [Русский](ru-DATA-FORMAT) | [Svenska](sv-DATA-FORMAT) | ไทย | [Türkçe](tr-DATA-FORMAT) | [Українська](uk-DATA-FORMAT) | [Tiếng Việt](vi-DATA-FORMAT) | [中文](zh-DATA-FORMAT)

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

> **Languages:** [English](th-DATA-FORMAT) · [العربية](th-DATA-FORMAT) · [Čeština](th-DATA-FORMAT) · [Deutsch](th-DATA-FORMAT) · [Español](th-DATA-FORMAT) · [فارسی](th-DATA-FORMAT) · [Français](th-DATA-FORMAT) · [हिन्दी](th-DATA-FORMAT) · [Bahasa Indonesia](th-DATA-FORMAT) · [Italiano](th-DATA-FORMAT) · [日本語](th-DATA-FORMAT) · [한국어](th-DATA-FORMAT) · [Nederlands](th-DATA-FORMAT) · [Polski](th-DATA-FORMAT) · [Português](th-DATA-FORMAT) · [Русский](th-DATA-FORMAT) · [Svenska](th-DATA-FORMAT) · ไทย · [Türkçe](th-DATA-FORMAT) · [Українська](th-DATA-FORMAT) · [Tiếng Việt](th-DATA-FORMAT) · [中文](th-DATA-FORMAT)

---

# รูปแบบข้อมูล

ความหมายของแต่ละส่วนในคอร์ปัส

## ไฟล์ `.prop`

`<codename>/<codename>[_<channel>]_<incremental>.prop` แต่ละไฟล์คือ `build.prop` **ฉบับเต็ม** สำหรับอุปกรณ์และ build หนึ่งเครื่องโดยเฉพาะ ในรูปแบบคุณสมบัติมาตรฐานของ Android:

- `key=value` หนึ่งคุณสมบัติต่อหนึ่งบรรทัด
- บรรทัดที่ขึ้นต้นด้วย `#` เป็นความคิดเห็น (แบนเนอร์ส่วนหัวเท่านั้น)
- คุณสมบัติถูก **รวมจากทุกพาร์ทิชัน**: system, system_ext, product, vendor, odm และอิมเมจ `_dlkm` อุปกรณ์จริงจะประกอบ `build.prop` จากทั้งหมดนี้ คอร์ปัสจำลองมุมมองที่ประกอบแล้วนั้น
- hash ของ verified boot ถูกรวมไว้เป็น **`ro.boot.vbmeta.digest`** (SHA-256 แบบเลขฐานสิบหกตัวพิมพ์เล็กของ `vbmeta` ของอุปกรณ์) อยู่ข้างคุณสมบัติ
- โดยทั่วไปมีจำนวนราว ~300-390 คุณสมบัติต่อ build

Channel ถูกเข้ารหัสไว้ในชื่อไฟล์: ไม่มีส่วนแทรก = stable, `_beta_` = beta, `_canary_` = canary ส่วน `<incremental>` คือหมายเลข incremental ของ build จาก Google

## `index.json`

ไฟล์ manifest ที่เครื่องอ่านได้ที่รากของที่เก็บโค้ด `devices` ระดับบนสุดคือรายการ codename ที่เรียงลำดับแล้ว แต่ละ codename มีเมตาดาตาฮาร์ดแวร์ (`model`, `soc`, `first_api_level`) และ map `channels` แต่ละ channel (`release`, `beta`, `canary`) อธิบาย build ล่าสุดของตนและแสดงรายการ build ล่าสุด:

| ฟิลด์ | ความหมาย |
|---|---|
| `model` | ชื่อทางการตลาด (เช่น `Pixel 8a`) ระดับอุปกรณ์ |
| `soc` | System-on-chip ระดับอุปกรณ์ |
| `first_api_level` | `ro.product.first_api_level` (API ที่อุปกรณ์เปิดตัวมาด้วย) ระดับอุปกรณ์ |
| `latest` | พาธสัมพัทธ์กับที่เก็บโค้ดไปยัง `.prop` ล่าสุดของ channel เท่ากับ `builds[0].prop` |
| `build` | Build ID ของ build ล่าสุด (เช่น `BP31.250610.004`) |
| `incremental` | หมายเลข incremental ของ build ล่าสุด |
| `security_patch` | `ro.build.version.security_patch` ของ build ล่าสุด |
| `android` | เวอร์ชัน Android ของ build ล่าสุด |
| `vbmeta_digest` | ค่า `ro.boot.vbmeta.digest` ของ build ล่าสุด |
| `source` | ไปป์ไลน์ที่สร้าง corpus ที่คอมมิต (`ci` หรือ `seed`) |
| `builds` | build ล่าสุดของ channel เรียงใหม่สุดก่อน (สูงสุด 8) แต่ละรายการ: `prop` (พาธ `.prop` สัมพัทธ์กับที่เก็บโค้ด), `build`, `incremental`, `security_patch`, `android`, `vbmeta_digest` |

ชื่อฟิลด์ที่มีอยู่มีความคงที่ อาจมีการเพิ่มฟิลด์ใหม่ แต่จะไม่มีการเปลี่ยนชื่อฟิลด์ใด

## Releases

ข้อมูลแต่ละระลอกคือ release ที่ติดแท็ก `build-YYYYMMDD` โดยมี `.prop` ทุกไฟล์แนบแยกต่างหากพร้อม `index.json` ใช้ release สำหรับสแนปช็อตที่ตรึงไว้ หรือใช้ `raw` จากที่เก็บโค้ดสำหรับความเป็นปัจจุบันตลอดเวลา

## ลายเซ็น

ทุก `.prop` และ `index.json` มีลายเซ็นแบบแยกอยู่ข้าง ๆ ที่ `<path>.sig`: หนึ่งบรรทัด `fp-victorgabriel7dev-buildprop-v1:<base64>` โดยที่ base64 คือลายเซ็น Ed25519 บน SHA-256 แบบ hex ตัวพิมพ์เล็กของไบต์ในไฟล์ กุญแจสาธารณะเผยแพร่แบบ raw (32 ไบต์) ที่ `keyring/fp-victorgabriel7dev-buildprop-v1.pub` ดังนั้น feed จึงตรวจสอบตัวเองได้: คำนวณ SHA-256 hex ของไฟล์ใหม่ ถอดรหัส `.sig` จาก base64 แล้วตรวจกับกุญแจนั้นด้วยตัวตรวจสอบ Ed25519 ใด ๆ ผู้บริโภคที่บังคับใช้ลายเซ็นจะดึง `<path>.sig` ข้างแต่ละไฟล์และปฏิเสธเมื่อไม่ตรงกันหรือไม่มีลายเซ็น

## แหล่งความจริง

ทุกอย่างถูกแยกออกมาจากอิมเมจ factory และ OTA อย่างเป็นทางการของ Google ([Google Android Images](https://developers.google.com/android/images), [หน้า Beta OTA](https://developer.android.com/about/versions/17/download-ota)) ไม่มีสิ่งใดถูกเขียนด้วยมือ ดู [FILE-STRUCTURE](th-FILE-STRUCTURE) สำหรับการจัดวาง และ [AI-AGENTS](th-AI-AGENTS) สำหรับสัญญาการนำไปใช้

<!-- doc-footer -->

---

> _เอกสารนี้สร้างขึ้นด้วย Claude (Anthropic) และดูแลโดย VictorGabriel7Dev ยินดีรับการแก้ไขและการปรับปรุง ดู [CONTRIBUTING.md](th-CONTRIBUTING)_
