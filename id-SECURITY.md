**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](id-SECURITY) · [العربية](id-SECURITY) · [Čeština](id-SECURITY) · [Deutsch](id-SECURITY) · [Español](id-SECURITY) · [فارسی](id-SECURITY) · [Français](id-SECURITY) · [हिन्दी](id-SECURITY) · Bahasa Indonesia · [Italiano](id-SECURITY) · [日本語](id-SECURITY) · [한국어](id-SECURITY) · [Nederlands](id-SECURITY) · [Polski](id-SECURITY) · [Português](id-SECURITY) · [Русский](id-SECURITY) · [Svenska](id-SECURITY) · [ไทย](id-SECURITY) · [Türkçe](id-SECURITY) · [Українська](id-SECURITY) · [Tiếng Việt](id-SECURITY) · [中文](id-SECURITY)

---

# Kebijakan Keamanan

## Cakupan

**Pixel Prop Builder** adalah arsip data **publik**, yaitu properti `build.prop` yang dipublikasikan oleh Google dalam image factory dan OTA resminya, ditambah toolchain yang mengekstraknya. Repositori ini tidak menyimpan rahasia, kredensial atau data pribadi, dan file `.prop` hanya berisi properti perangkat yang tersedia untuk umum.

Oleh karena itu, masalah yang relevan dengan keamanan terbatas pada **toolchain** (skrip ekstraksi dan workflow), misalnya:

- sebuah dependensi atau langkah penanganan image yang dapat menjalankan kode tidak tepercaya selama ekstraksi;
- kesalahan konfigurasi workflow yang dapat membocorkan token atau mempublikasikan sesuatu yang tidak diinginkan;
- kekhawatiran supply-chain pada `requirements.sh` atau submodule.

## Pelaporan

Harap laporkan secara privat alih-alih membuka issue publik:

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

Sertakan apa yang Anda temukan, cara mereproduksinya, dan dampaknya. Anda akan mendapatkan tanda terima dan, setelah ditangani, kredit dalam changelog jika Anda menginginkannya.

## Di luar cakupan

- Isi dari data `.prop` itu sendiri (ini adalah data publik Google).
- Perangkat yang hilang atau usang, itu adalah issue biasa, bukan laporan keamanan.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VictorGabriel7Dev. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
