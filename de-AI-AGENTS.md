**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | Deutsch | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](de-AI-AGENTS) · [العربية](de-AI-AGENTS) · [Čeština](de-AI-AGENTS) · Deutsch · [Español](de-AI-AGENTS) · [فارسی](de-AI-AGENTS) · [Français](de-AI-AGENTS) · [हिन्दी](de-AI-AGENTS) · [Bahasa Indonesia](de-AI-AGENTS) · [Italiano](de-AI-AGENTS) · [日本語](de-AI-AGENTS) · [한국어](de-AI-AGENTS) · [Nederlands](de-AI-AGENTS) · [Polski](de-AI-AGENTS) · [Português](de-AI-AGENTS) · [Русский](de-AI-AGENTS) · [Svenska](de-AI-AGENTS) · [ไทย](de-AI-AGENTS) · [Türkçe](de-AI-AGENTS) · [Українська](de-AI-AGENTS) · [Tiếng Việt](de-AI-AGENTS) · [中文](de-AI-AGENTS)

---

# KI-Agenten

Dieser Korpus ist dafür gebaut, von Programmen und Agenten konsumiert und nicht nur von Menschen gelesen zu werden. Diese Seite ist der Datenvertrag.

## Was du bekommst

- **`index.json`** im Repository-Stammverzeichnis: ein maschinenlesbares Manifest, das jedes Gerät seinen Kanälen und dem jeweils neuesten Build zuordnet, mit den wichtigsten Fingerprint-Feldern. Das ist der Einstiegspunkt, lies es zuerst.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: die vollständige, zusammengeführte `build.prop` für genau ein Gerät und einen Build. Einfache `key=value`-Zeilen, eine pro Eigenschaft.
- **Datierte Releases** getaggt mit `build-YYYYMMDD`: jede `.prop` einzeln angehängt, plus `index.json`. Beobachte die Releases, um bei jeder Welle benachrichtigt zu werden.

## Form von `index.json`

Ein JSON-Objekt, das nach Gerätecodenamen verschlüsselt ist. Jedes Gerät ordnet den Kanal (`stable`/`beta`/`canary`) den Metadaten des neuesten Builds zu:

```json
{
  "devices": ["akita", "husky", "..."],
  "akita": {
    "stable": {
      "model": "Pixel 8a",
      "soc": "...",
      "first_api_level": "34",
      "security_patch": "2026-11-05",
      "android": "16",
      "build": "BP31.250610.004",
      "incremental": "16938170",
      "vbmeta_digest": "<sha256 hex>",
      "file": "akita/akita_16938170.prop"
    }
  }
}
```

Feldnamen sind stabil. Neue Felder können mit der Zeit hinzukommen, bestehende werden aber nicht umbenannt. Lokalisiere die `.prop` immer über das Feld `file`, konstruiere den Pfad nicht von Hand.

## Form von `.prop`

Jede `.prop` ist der **vollständige** Satz von Eigenschaften für diesen Build, zusammengeführt aus **allen Partitionen** (system, system_ext, product, vendor, odm und den `_dlkm`-Images), plus dem Verified-Boot-Hash `ro.boot.vbmeta.digest`. Es ist eine einfache Properties-Datei: `key=value`, eine pro Zeile, Kommentare beginnen mit `#`. Parse sie wie eine standardmäßige Android-`build.prop`.

## Wie man konsumiert

1. Hole `index.json` (raw aus dem Repo oder aus dem neuesten Release-Asset).
2. Wähle das Gerät und den Kanal, den du brauchst, lies dessen `file`.
3. Hole diese `.prop` (raw aus dem Repo oder das passende Release-Asset).
4. Parse die `key=value`-Zeilen, ignoriere Kommentarzeilen.

Bevorzuge die Release-Assets für einen gepinnten, zeitpunktbezogenen Snapshot. Bevorzuge das Repo-`raw` für den jeweils aktuellsten Stand.

## Als Agent beitragen

Beitragende aus Agenten und Automatisierung sind willkommen, gemessen an derselben Review-Latte wie Menschen. Bearbeite `.prop` oder `index.json` nicht von Hand (sie werden neu generiert). Schlage stattdessen Änderungen an der Toolchain vor. Siehe [CONTRIBUTING](de-CONTRIBUTING).

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VictorGabriel7Dev gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
