**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | Nederlands | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](nl-AI-AGENTS) · [العربية](nl-AI-AGENTS) · [Čeština](nl-AI-AGENTS) · [Deutsch](nl-AI-AGENTS) · [Español](nl-AI-AGENTS) · [فارسی](nl-AI-AGENTS) · [Français](nl-AI-AGENTS) · [हिन्दी](nl-AI-AGENTS) · [Bahasa Indonesia](nl-AI-AGENTS) · [Italiano](nl-AI-AGENTS) · [日本語](nl-AI-AGENTS) · [한국어](nl-AI-AGENTS) · Nederlands · [Polski](nl-AI-AGENTS) · [Português](nl-AI-AGENTS) · [Русский](nl-AI-AGENTS) · [Svenska](nl-AI-AGENTS) · [ไทย](nl-AI-AGENTS) · [Türkçe](nl-AI-AGENTS) · [Українська](nl-AI-AGENTS) · [Tiếng Việt](nl-AI-AGENTS) · [中文](nl-AI-AGENTS)

---

# AI agents

Dit corpus is gebouwd om door programma's en agents verbruikt te worden, niet alleen door mensen gelezen te worden. Deze pagina is het datacontract.

## Wat je krijgt

- **`index.json`** in de root van de repository: een machineleesbaar manifest dat elk apparaat koppelt aan zijn kanalen, elk met zijn recente builds en de fingerprint-velden van de nieuwste. Dit is het startpunt, lees het eerst.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: de volledige, samengevoegde `build.prop` voor één exact apparaat en build. Eenvoudige `key=value`-regels, één per eigenschap.
- **Gedateerde releases** getagd `build-YYYYMMDD`: elke `.prop` afzonderlijk bijgevoegd, plus `index.json`. Volg de releases om bij elke golf op de hoogte te worden gebracht.

## Vorm van `index.json`

`devices` koppelt elke codename aan zijn hardware-metadata (`model`, `soc`, `first_api_level`) en een `channels`-map. Elk kanaal (`release`, `beta`, `canary`) draagt de velden van zijn nieuwste build plus een `builds`-lijst van de recente builds, nieuwste eerst:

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

Veldnamen zijn stabiel. Na verloop van tijd kunnen er nieuwe velden worden toegevoegd, maar bestaande worden niet hernoemd. Gebruik het `latest`-veld (of een willekeurige `builds[].prop`) om een `.prop` te vinden, bouw het pad niet met de hand na.

## Vorm van `.prop`

Elke `.prop` is de **volledige** set eigenschappen voor die build, samengevoegd over **elke partitie** (system, system_ext, product, vendor, odm en de `_dlkm`-images), plus de verified-boot-hash `ro.boot.vbmeta.digest`. Het is een eenvoudig eigenschappenbestand: `key=value`, één per regel, commentaren beginnen met `#`. Parseer het als een standaard Android-`build.prop`.

## Hoe te verbruiken

1. Haal `index.json` op (raw uit de repo, of uit het nieuwste release-asset).
2. Kies het apparaat en kanaal dat je nodig hebt, lees zijn `file`.
3. Haal die `.prop` op (raw uit de repo, of het bijbehorende release-asset).
4. Parseer `key=value`-regels, negeer commentaarregels.

Geef de voorkeur aan de release-assets voor een vastgezette momentopname. Geef de voorkeur aan de repo-`raw` voor altijd-nieuwste.

## Bijdragen als agent

Bijdragers die agents of automatisering zijn, zijn welkom en worden aan dezelfde reviewlat gehouden als mensen. Bewerk `.prop` of `index.json` niet met de hand (ze worden opnieuw gegenereerd). Stel in plaats daarvan wijzigingen aan de toolchain voor. Zie [CONTRIBUTING](nl-CONTRIBUTING).

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VictorGabriel7Dev. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
