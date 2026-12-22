**Languages:** [English](DATA-FORMAT) | [العربية](ar-DATA-FORMAT) | Čeština | [Deutsch](de-DATA-FORMAT) | [Español](es-DATA-FORMAT) | [فارسی](fa-DATA-FORMAT) | [Français](fr-DATA-FORMAT) | [हिन्दी](hi-DATA-FORMAT) | [Bahasa Indonesia](id-DATA-FORMAT) | [Italiano](it-DATA-FORMAT) | [日本語](ja-DATA-FORMAT) | [한국어](ko-DATA-FORMAT) | [Nederlands](nl-DATA-FORMAT) | [Polski](pl-DATA-FORMAT) | [Português](pt-DATA-FORMAT) | [Русский](ru-DATA-FORMAT) | [Svenska](sv-DATA-FORMAT) | [ไทย](th-DATA-FORMAT) | [Türkçe](tr-DATA-FORMAT) | [Українська](uk-DATA-FORMAT) | [Tiếng Việt](vi-DATA-FORMAT) | [中文](zh-DATA-FORMAT)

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

> **Languages:** [English](cs-DATA-FORMAT) · [العربية](cs-DATA-FORMAT) · Čeština · [Deutsch](cs-DATA-FORMAT) · [Español](cs-DATA-FORMAT) · [فارسی](cs-DATA-FORMAT) · [Français](cs-DATA-FORMAT) · [हिन्दी](cs-DATA-FORMAT) · [Bahasa Indonesia](cs-DATA-FORMAT) · [Italiano](cs-DATA-FORMAT) · [日本語](cs-DATA-FORMAT) · [한국어](cs-DATA-FORMAT) · [Nederlands](cs-DATA-FORMAT) · [Polski](cs-DATA-FORMAT) · [Português](cs-DATA-FORMAT) · [Русский](cs-DATA-FORMAT) · [Svenska](cs-DATA-FORMAT) · [ไทย](cs-DATA-FORMAT) · [Türkçe](cs-DATA-FORMAT) · [Українська](cs-DATA-FORMAT) · [Tiếng Việt](cs-DATA-FORMAT) · [中文](cs-DATA-FORMAT)

---

# Datový formát

Co znamená každá část korpusu.

## Soubory `.prop`

Každý `<codename>/<codename>[_<channel>]_<incremental>.prop` je **kompletní** `build.prop` pro jedno přesné zařízení a sestavení, ve standardním formátu vlastností Androidu:

- `key=value`, jedna vlastnost na řádek.
- Řádky začínající `#` jsou komentáře (pouze hlavičkový banner).
- Vlastnosti jsou **sloučeny napříč všemi oddíly**: system, system_ext, product, vendor, odm a obrazy `_dlkm`. Skutečné zařízení skládá `build.prop` ze všech těchto. Korpus reprodukuje tento složený pohled.
- Hash verified boot je zahrnut jako **`ro.boot.vbmeta.digest`** (SHA-256 v malých hexadecimálních znacích z `vbmeta` zařízení), spolu s vlastnostmi.
- Počet je obvykle ~300-390 vlastností na sestavení.

Kanál je zakódován v názvu souboru: žádný infix = stable, `_beta_` = beta, `_canary_` = canary. `<incremental>` je inkrementální číslo sestavení od Googlu.

## `index.json`

Strojově čitelný manifest v kořeni repozitáře. Nejvyšší úroveň `devices` je seřazený seznam kódových názvů. Každý kódový název nese metadata hardwaru (`model`, `soc`, `first_api_level`) a mapu `channels`. Každý kanál (`release`, `beta`, `canary`) popisuje své nejnovější sestavení a uvádí ta nedávná:

| Pole | Význam |
|---|---|
| `model` | Marketingový název (např. `Pixel 8a`). Na úrovni zařízení. |
| `soc` | System-on-chip. Na úrovni zařízení. |
| `first_api_level` | `ro.product.first_api_level` (API, se kterým zařízení vyšlo). Na úrovni zařízení. |
| `latest` | Cesta k nejnovějšímu `.prop` kanálu relativní k repozitáři. Rovná se `builds[0].prop`. |
| `build` | ID nejnovějšího sestavení (např. `BP31.250610.004`). |
| `incremental` | Inkrementální číslo nejnovějšího sestavení. |
| `security_patch` | `ro.build.version.security_patch` nejnovějšího sestavení. |
| `android` | Verze Androidu nejnovějšího sestavení. |
| `vbmeta_digest` | `ro.boot.vbmeta.digest` nejnovějšího sestavení. |
| `source` | Pipeline, která vytvořila odevzdaný korpus (`ci` nebo `seed`). |
| `builds` | Nedávná sestavení kanálu, nejnovější první (až 8). Každá položka: `prop` (cesta k `.prop` relativní k repozitáři), `build`, `incremental`, `security_patch`, `android`, `vbmeta_digest`. |

Existující názvy polí jsou stabilní. Nová pole mohou být přidána, žádné nejsou přejmenovávány.

## Vydání

Každá datová vlna je vydání se značkou `build-YYYYMMDD`, s každým `.prop` přiloženým samostatně plus `index.json`. Pro připnutý snímek použijte vydání, nebo `raw` z repozitáře pro vždy nejnovější.

## Podpisy

Každý `.prop` a `index.json` má vedle sebe oddělený podpis v `<path>.sig`: jeden řádek, `fp-victorgabriel7dev-buildprop-v1:<base64>`, kde base64 je podpis Ed25519 nad SHA-256 v hex malými písmeny z bajtů souboru. Veřejný klíč je publikován v surové podobě (32 bajtů) v `keyring/fp-victorgabriel7dev-buildprop-v1.pub`, takže se feed ověří sám: znovu vypočítejte hex SHA-256 souboru, dekódujte `.sig` z base64 a ověřte jej proti tomuto klíči libovolným ověřovačem Ed25519. Konzument, který podpisy vynucuje, stáhne `<path>.sig` vedle každého souboru a odmítne jej při neshodě nebo chybějícím podpisu.

## Zdroj pravdy

Vše je extrahováno z oficiálních továrních a OTA obrazů Googlu ([Google Android Images](https://developers.google.com/android/images), [stránky Beta OTA](https://developer.android.com/about/versions/17/download-ota)). Nic není psáno ručně. Viz [FILE-STRUCTURE](cs-FILE-STRUCTURE) ohledně uspořádání a [AI-AGENTS](cs-AI-AGENTS) ohledně kontraktu pro konzumaci.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VictorGabriel7Dev. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
