**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | Nederlands | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](nl-CONTRIBUTING) · [العربية](nl-CONTRIBUTING) · [Čeština](nl-CONTRIBUTING) · [Deutsch](nl-CONTRIBUTING) · [Español](nl-CONTRIBUTING) · [فارسی](nl-CONTRIBUTING) · [Français](nl-CONTRIBUTING) · [हिन्दी](nl-CONTRIBUTING) · [Bahasa Indonesia](nl-CONTRIBUTING) · [Italiano](nl-CONTRIBUTING) · [日本語](nl-CONTRIBUTING) · [한국어](nl-CONTRIBUTING) · Nederlands · [Polski](nl-CONTRIBUTING) · [Português](nl-CONTRIBUTING) · [Русский](nl-CONTRIBUTING) · [Svenska](nl-CONTRIBUTING) · [ไทย](nl-CONTRIBUTING) · [Türkçe](nl-CONTRIBUTING) · [Українська](nl-CONTRIBUTING) · [Tiếng Việt](nl-CONTRIBUTING) · [中文](nl-CONTRIBUTING)

---

# Contributing

Bedankt voor je interesse in **Pixel Prop Builder**. Deze repository is een automatisch bijgewerkt archief van echte Pixel-`build.prop`-gegevens plus de kleine toolchain die het extraheert. Bijdragen zijn welkom, van mensen en van agents evengoed.

## Wat dit project is

De `.prop`-bestanden en `index.json` worden **gegenereerd** uit Googles officiële factory- en OTA-images door de scripts in deze repository en door `.github/workflows/build.yml`. Ze worden niet met de hand geschreven. De pijplijn houdt het corpus automatisch actueel en brengt bij elke golf een gedateerde release (`build-YYYYMMDD`) uit.

## Hoe te helpen

- **Ontbreekt een apparaat, klopt het niet of is het verouderd?** Open een issue met de apparaat-codename en het kanaal (stable/beta/canary). Het archief volgt wat Google daadwerkelijk publiceert, dus een apparaat verschijnt pas zodra er een image beschikbaar is.
- **Verbeter de toolchain.** Fixes voor `requirements.sh`, `download_latest_ota_build.sh`, `extract_images.sh`, `build_props.sh`, `collect_prop.sh`, `pixel_fullprop.py`, `pixel_factory.py` of `gen_index.py` zijn welkom: betere dekking van pakketbeheerders, robuustere afhandeling van images, duidelijkere fouten.
- **Vertalingen.** De README wordt in 22 talen geleverd en de docs in `docs/<lang>/`. Houd een vertaling trouw aan de Engelse bron en raak link-doelen, code of paden niet aan.

## Regels

- **Bewerk `.prop`-bestanden of `index.json` niet met de hand.** Ze worden opnieuw gegenereerd. Een handmatige bewerking wordt bij de volgende golf overschreven. Fix in plaats daarvan de extractor.
- **Engels** voor code, commentaren en commit-berichten.
- Houd de extractie **laag in geheugengebruik en deterministisch** (één partitie per keer), zoals de scripts al werken.
- Draai `./requirements.sh` en vervolgens de extractie lokaal om een toolchain-wijziging te verifiëren voordat je een PR opent.

## AI en agents

Bijdragers die agents zijn, zijn welkom en worden aan dezelfde reviewlat gehouden als mensen. `index.json` is een machineleesbaar contract en elke `.prop` is een eenvoudig key/value-bestand. Zie [`docs/AI-AGENTS.md`](nl-AI-AGENTS) voor het datacontract.

## Licentie

Door bij te dragen ga je ermee akkoord dat je bijdrage wordt gelicentieerd onder de **GNU GPL-3.0-or-later** van het project.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VictorGabriel7Dev. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
