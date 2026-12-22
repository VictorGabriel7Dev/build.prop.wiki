**Languages:** [English](DATA-FORMAT) | [العربية](ar-DATA-FORMAT) | [Čeština](cs-DATA-FORMAT) | Deutsch | [Español](es-DATA-FORMAT) | [فارسی](fa-DATA-FORMAT) | [Français](fr-DATA-FORMAT) | [हिन्दी](hi-DATA-FORMAT) | [Bahasa Indonesia](id-DATA-FORMAT) | [Italiano](it-DATA-FORMAT) | [日本語](ja-DATA-FORMAT) | [한국어](ko-DATA-FORMAT) | [Nederlands](nl-DATA-FORMAT) | [Polski](pl-DATA-FORMAT) | [Português](pt-DATA-FORMAT) | [Русский](ru-DATA-FORMAT) | [Svenska](sv-DATA-FORMAT) | [ไทย](th-DATA-FORMAT) | [Türkçe](tr-DATA-FORMAT) | [Українська](uk-DATA-FORMAT) | [Tiếng Việt](vi-DATA-FORMAT) | [中文](zh-DATA-FORMAT)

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

> **Languages:** [English](de-DATA-FORMAT) · [العربية](de-DATA-FORMAT) · [Čeština](de-DATA-FORMAT) · Deutsch · [Español](de-DATA-FORMAT) · [فارسی](de-DATA-FORMAT) · [Français](de-DATA-FORMAT) · [हिन्दी](de-DATA-FORMAT) · [Bahasa Indonesia](de-DATA-FORMAT) · [Italiano](de-DATA-FORMAT) · [日本語](de-DATA-FORMAT) · [한국어](de-DATA-FORMAT) · [Nederlands](de-DATA-FORMAT) · [Polski](de-DATA-FORMAT) · [Português](de-DATA-FORMAT) · [Русский](de-DATA-FORMAT) · [Svenska](de-DATA-FORMAT) · [ไทย](de-DATA-FORMAT) · [Türkçe](de-DATA-FORMAT) · [Українська](de-DATA-FORMAT) · [Tiếng Việt](de-DATA-FORMAT) · [中文](de-DATA-FORMAT)

---

# Datenformat

Was jeder Teil des Korpus bedeutet.

## Die `.prop`-Dateien

Jede `<codename>/<codename>[_<channel>]_<incremental>.prop` ist die **vollständige** `build.prop` für genau ein Gerät und einen Build, im standardmäßigen Android-Properties-Format:

- `key=value`, eine Eigenschaft pro Zeile.
- Zeilen, die mit `#` beginnen, sind Kommentare (nur das Header-Banner).
- Eigenschaften werden **über alle Partitionen zusammengeführt**: system, system_ext, product, vendor, odm und die `_dlkm`-Images. Ein echtes Gerät setzt `build.prop` aus all diesen zusammen. Der Korpus reproduziert diese zusammengesetzte Sicht.
- Der Verified-Boot-Hash ist als **`ro.boot.vbmeta.digest`** enthalten (Kleinbuchstaben-Hex-SHA-256 des `vbmeta` des Geräts), neben den Eigenschaften.
- Die Anzahl liegt typischerweise bei ~300-390 Eigenschaften pro Build.

Der Kanal wird im Dateinamen kodiert: kein Infix = stable, `_beta_` = beta, `_canary_` = canary. Der `<incremental>` ist Googles Build-Incremental-Nummer.

## `index.json`

Ein maschinenlesbares Manifest im Repository-Stammverzeichnis. Das oberste `devices` ist die sortierte Liste der Codenamen. Jeder Codename trägt Hardware-Metadaten (`model`, `soc`, `first_api_level`) und eine `channels`-Zuordnung. Jeder Kanal (`release`, `beta`, `canary`) beschreibt seinen neuesten Build und listet die jüngsten auf:

| Feld | Bedeutung |
|---|---|
| `model` | Marketingname (z. B. `Pixel 8a`). Geräteebene. |
| `soc` | System-on-Chip. Geräteebene. |
| `first_api_level` | `ro.product.first_api_level` (das API-Level, mit dem das Gerät eingeführt wurde). Geräteebene. |
| `latest` | Repo-relativer Pfad zur neuesten `.prop` des Kanals. Entspricht `builds[0].prop`. |
| `build` | Build-ID des neuesten Builds (z. B. `BP31.250610.004`). |
| `incremental` | Build-Incremental-Nummer des neuesten Builds. |
| `security_patch` | `ro.build.version.security_patch` des neuesten Builds. |
| `android` | Android-Version des neuesten Builds. |
| `vbmeta_digest` | Der `ro.boot.vbmeta.digest` des neuesten Builds. |
| `source` | Pipeline, die den committeten Korpus erzeugt hat (`ci` oder `seed`). |
| `builds` | Jüngste Builds des Kanals, neueste zuerst (bis zu 8). Jeder Eintrag: `prop` (Repo-relativer `.prop`-Pfad), `build`, `incremental`, `security_patch`, `android`, `vbmeta_digest`. |

Bestehende Feldnamen sind stabil. Neue Felder können hinzukommen, keines wird umbenannt.

## Releases

Jede Datenwelle ist ein Release, getaggt mit `build-YYYYMMDD`, mit jeder `.prop` einzeln angehängt plus `index.json`. Verwende ein Release für einen gepinnten Snapshot oder das Repo-`raw` für den jeweils aktuellsten Stand.

## Signaturen

Jede `.prop` und `index.json` hat daneben eine abgetrennte Signatur unter `<path>.sig`: eine Zeile, `fp-victorgabriel7dev-buildprop-v1:<base64>`, wobei das base64 eine Ed25519-Signatur über das kleingeschriebene Hex-SHA-256 der Dateibytes ist. Der öffentliche Schlüssel wird roh (32 Bytes) unter `keyring/fp-victorgabriel7dev-buildprop-v1.pub` veröffentlicht, sodass sich der Feed selbst verifiziert: Berechne das Hex-SHA-256 der Datei neu, dekodiere die `.sig` aus base64 und prüfe sie mit einem beliebigen Ed25519-Verifizierer gegen diesen Schlüssel. Ein Consumer, der Signaturen erzwingt, holt `<path>.sig` neben jeder Datei und lehnt sie bei einer Abweichung oder einer fehlenden Signatur ab.

## Quelle der Wahrheit

Alles wird aus Googles offiziellen Factory- und OTA-Images extrahiert ([Google Android Images](https://developers.google.com/android/images), [Beta OTA pages](https://developer.android.com/about/versions/17/download-ota)). Nichts ist von Hand geschrieben. Siehe [FILE-STRUCTURE](de-FILE-STRUCTURE) für den Aufbau und [AI-AGENTS](de-AI-AGENTS) für den Konsum-Vertrag.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VictorGabriel7Dev gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
