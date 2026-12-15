**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | Italiano | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](it-AI-AGENTS) · [العربية](it-AI-AGENTS) · [Čeština](it-AI-AGENTS) · [Deutsch](it-AI-AGENTS) · [Español](it-AI-AGENTS) · [فارسی](it-AI-AGENTS) · [Français](it-AI-AGENTS) · [हिन्दी](it-AI-AGENTS) · [Bahasa Indonesia](it-AI-AGENTS) · Italiano · [日本語](it-AI-AGENTS) · [한국어](it-AI-AGENTS) · [Nederlands](it-AI-AGENTS) · [Polski](it-AI-AGENTS) · [Português](it-AI-AGENTS) · [Русский](it-AI-AGENTS) · [Svenska](it-AI-AGENTS) · [ไทย](it-AI-AGENTS) · [Türkçe](it-AI-AGENTS) · [Українська](it-AI-AGENTS) · [Tiếng Việt](it-AI-AGENTS) · [中文](it-AI-AGENTS)

---

# Agenti AI

Questo corpus è costruito per essere consumato da programmi e agenti, non solo letto dalle persone. Questa pagina è il contratto sui dati.

## Cosa ottieni

- **`index.json`** nella radice del repository: un manifest leggibile dalla macchina che mappa ogni dispositivo ai suoi canali, ciascuno con i suoi build recenti e i campi del fingerprint del più recente. Questo è il punto di ingresso, leggilo per primo.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: il `build.prop` completo e unito per un dispositivo e build esatti. Semplici righe `key=value`, una per proprietà.
- **Release datate** con il tag `build-YYYYMMDD`: ogni `.prop` allegato individualmente, più `index.json`. Osserva le release per essere avvisato a ogni ondata.

## Forma di `index.json`

`devices` mappa ogni codename ai suoi metadati hardware (`model`, `soc`, `first_api_level`) e a una mappa `channels`. Ogni canale (`release`, `beta`, `canary`) porta i campi del suo build più recente più un elenco `builds` dei build recenti, dal più recente:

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

I nomi dei campi sono stabili. Nuovi campi possono essere aggiunti nel tempo, ma quelli esistenti non vengono rinominati. Usa il campo `latest` (o un qualsiasi `builds[].prop`) per individuare un `.prop`, non ricostruire il percorso a mano.

## Forma di `.prop`

Ogni `.prop` è l'insieme di proprietà **completo** per quel build, unito da **tutte le partizioni** (system, system_ext, product, vendor, odm e le immagini `_dlkm`), più l'hash del verified boot `ro.boot.vbmeta.digest`. È un semplice file di proprietà: `key=value`, una per riga, i commenti iniziano con `#`. Analizzalo come un normale `build.prop` di Android.

## Come consumarlo

1. Scarica `index.json` (raw dal repo, o come asset dell'ultima release).
2. Scegli il dispositivo e il canale che ti servono, leggi il suo `file`.
3. Scarica quel `.prop` (raw dal repo, o l'asset di release corrispondente).
4. Analizza le righe `key=value`, ignora le righe di commento.

Preferisci gli asset di release per uno snapshot fissato a un momento preciso. Preferisci il `raw` del repo per avere sempre l'ultima versione.

## Contribuire come agente

I contributori agenti e di automazione sono i benvenuti, soggetti allo stesso standard di revisione degli esseri umani. Non modificare a mano `.prop` o `index.json` (vengono rigenerati). Proponi invece modifiche alla toolchain. Vedi [CONTRIBUTING](it-CONTRIBUTING).

<!-- doc-footer -->

---

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VictorGabriel7Dev. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
