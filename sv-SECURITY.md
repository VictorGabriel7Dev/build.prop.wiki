**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | Svenska | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](sv-SECURITY) · [العربية](sv-SECURITY) · [Čeština](sv-SECURITY) · [Deutsch](sv-SECURITY) · [Español](sv-SECURITY) · [فارسی](sv-SECURITY) · [Français](sv-SECURITY) · [हिन्दी](sv-SECURITY) · [Bahasa Indonesia](sv-SECURITY) · [Italiano](sv-SECURITY) · [日本語](sv-SECURITY) · [한국어](sv-SECURITY) · [Nederlands](sv-SECURITY) · [Polski](sv-SECURITY) · [Português](sv-SECURITY) · [Русский](sv-SECURITY) · Svenska · [ไทย](sv-SECURITY) · [Türkçe](sv-SECURITY) · [Українська](sv-SECURITY) · [Tiếng Việt](sv-SECURITY) · [中文](sv-SECURITY)

---

# Säkerhetspolicy

## Omfattning

**Pixel Prop Builder** är ett arkiv med **offentliga** data - `build.prop`-egenskaperna som Google publicerar i sina officiella factory- och OTA-avbilder, plus verktygskedjan som extraherar dem. Förvaret innehåller inga hemligheter, autentiseringsuppgifter eller privata data, och `.prop`-filerna innehåller endast offentligt tillgängliga enhetsegenskaper.

Säkerhetsrelevanta problem är därför begränsade till **verktygskedjan** (extraktionsskripten och arbetsflödet), till exempel:

- ett beroende eller ett avbildshanteringssteg som skulle kunna köra opålitlig kod under extraktionen;
- en felkonfiguration av arbetsflödet som skulle kunna läcka en token eller publicera något oavsiktligt;
- ett leveranskedjeproblem i `requirements.sh` eller submodulen/submodulerna.

## Rapportering

Rapportera privat i stället för att öppna ett offentligt issue:

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

Inkludera vad du hittade, hur det kan reproduceras och vilken påverkan det har. Du får en bekräftelse och, när det är åtgärdat, erkännande i ändringsloggen om du vill.

## Inte inom omfattningen

- Innehållet i själva `.prop`-datan (det är offentliga Google-data).
- Enheter som saknas eller är inaktuella - det är ett vanligt issue, inte en säkerhetsrapport.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VictorGabriel7Dev. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
