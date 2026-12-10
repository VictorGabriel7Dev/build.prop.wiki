**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | Nederlands | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](nl-SECURITY) · [العربية](nl-SECURITY) · [Čeština](nl-SECURITY) · [Deutsch](nl-SECURITY) · [Español](nl-SECURITY) · [فارسی](nl-SECURITY) · [Français](nl-SECURITY) · [हिन्दी](nl-SECURITY) · [Bahasa Indonesia](nl-SECURITY) · [Italiano](nl-SECURITY) · [日本語](nl-SECURITY) · [한국어](nl-SECURITY) · Nederlands · [Polski](nl-SECURITY) · [Português](nl-SECURITY) · [Русский](nl-SECURITY) · [Svenska](nl-SECURITY) · [ไทย](nl-SECURITY) · [Türkçe](nl-SECURITY) · [Українська](nl-SECURITY) · [Tiếng Việt](nl-SECURITY) · [中文](nl-SECURITY)

---

# Security Policy

## Reikwijdte

**Pixel Prop Builder** is een archief van **publieke** gegevens, de `build.prop`-eigenschappen die Google publiceert in zijn officiële factory- en OTA-images, plus de toolchain die het extraheert. De repository bevat geen geheimen, inloggegevens of privégegevens, en de `.prop`-bestanden bevatten alleen publiek beschikbare apparaateigenschappen.

Beveiligingsrelevante kwesties zijn daarom beperkt tot de **toolchain** (de extractiescripts en de workflow), bijvoorbeeld:

- een afhankelijkheid of image-verwerkingsstap die tijdens de extractie niet-vertrouwde code zou kunnen uitvoeren;
- een verkeerd geconfigureerde workflow die een token zou kunnen lekken of iets onbedoelds zou kunnen publiceren;
- een supply-chain-zorg in `requirements.sh` of de submodule(s).

## Melden

Meld het alsjeblieft privé in plaats van een publiek issue te openen:

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

Vermeld wat je hebt gevonden, hoe het te reproduceren is en de impact. Je krijgt een bevestiging en, zodra het is aangepakt, vermelding in de changelog als je dat wilt.

## Niet in reikwijdte

- De inhoud van de `.prop`-gegevens zelf (het zijn publieke Google-gegevens).
- Apparaten die ontbreken of verouderd zijn, dat is een normaal issue, geen beveiligingsmelding.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VictorGabriel7Dev. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
