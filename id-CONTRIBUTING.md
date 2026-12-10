**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | Bahasa Indonesia | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](id-CONTRIBUTING) · [العربية](id-CONTRIBUTING) · [Čeština](id-CONTRIBUTING) · [Deutsch](id-CONTRIBUTING) · [Español](id-CONTRIBUTING) · [فارسی](id-CONTRIBUTING) · [Français](id-CONTRIBUTING) · [हिन्दी](id-CONTRIBUTING) · Bahasa Indonesia · [Italiano](id-CONTRIBUTING) · [日本語](id-CONTRIBUTING) · [한국어](id-CONTRIBUTING) · [Nederlands](id-CONTRIBUTING) · [Polski](id-CONTRIBUTING) · [Português](id-CONTRIBUTING) · [Русский](id-CONTRIBUTING) · [Svenska](id-CONTRIBUTING) · [ไทย](id-CONTRIBUTING) · [Türkçe](id-CONTRIBUTING) · [Українська](id-CONTRIBUTING) · [Tiếng Việt](id-CONTRIBUTING) · [中文](id-CONTRIBUTING)

---

# Berkontribusi

Terima kasih atas minat Anda pada **Pixel Prop Builder**. Repositori ini adalah arsip data `build.prop` Pixel asli yang diperbarui otomatis, ditambah toolchain kecil yang mengekstraknya. Kontribusi diterima, dari manusia maupun dari agen.

## Apa proyek ini

File `.prop` dan `index.json` **dihasilkan** dari image factory dan OTA resmi Google oleh skrip dalam repositori ini dan oleh `.github/workflows/build.yml`. Keduanya tidak ditulis tangan. Pipeline menjaga korpus tetap mutakhir secara otomatis dan membuat rilis bertanggal (`build-YYYYMMDD`) untuk setiap gelombang.

## Cara membantu

- **Ada perangkat yang hilang, salah atau usang?** Buka issue dengan codename perangkat dan channel-nya (stable/beta/canary). Arsip mengikuti apa yang benar-benar dipublikasikan Google, jadi sebuah perangkat baru muncul setelah image-nya tersedia.
- **Perbaiki toolchain.** Perbaikan untuk `requirements.sh`, `download_latest_ota_build.sh`, `extract_images.sh`, `build_props.sh`, `collect_prop.sh`, `pixel_fullprop.py`, `pixel_factory.py` atau `gen_index.py` diterima: cakupan manajer paket yang lebih baik, penanganan image yang lebih tangguh, pesan error yang lebih jelas.
- **Terjemahan.** README tersedia dalam 22 bahasa dan dokumen di `docs/<lang>/`. Jaga agar terjemahan tetap setia pada sumber bahasa Inggris dan jangan ubah target tautan, kode atau path.

## Aturan

- **Jangan menyunting file `.prop` atau `index.json` secara manual.** Keduanya diregenerasi. Suntingan manual ditimpa pada gelombang berikutnya. Perbaiki ekstraktornya.
- **Bahasa Inggris** untuk kode, komentar dan pesan commit.
- Jaga agar ekstraksi tetap **hemat memori dan deterministik** (satu partisi pada satu waktu), sebagaimana skrip sudah bekerja.
- Jalankan `./requirements.sh` lalu ekstraksi secara lokal untuk memverifikasi perubahan toolchain sebelum membuka PR.

## AI dan agen

Kontributor agen diterima, dengan standar tinjauan yang sama seperti manusia. `index.json` adalah kontrak yang dapat dibaca mesin dan setiap `.prop` adalah file key/value biasa. Lihat [`docs/AI-AGENTS.md`](id-AI-AGENTS) untuk kontrak data.

## Lisensi

Dengan berkontribusi, Anda setuju bahwa kontribusi Anda dilisensikan di bawah **GNU GPL-3.0-or-later** proyek ini.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VictorGabriel7Dev. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
