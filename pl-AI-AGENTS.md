**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | Polski | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](pl-AI-AGENTS) · [العربية](pl-AI-AGENTS) · [Čeština](pl-AI-AGENTS) · [Deutsch](pl-AI-AGENTS) · [Español](pl-AI-AGENTS) · [فارسی](pl-AI-AGENTS) · [Français](pl-AI-AGENTS) · [हिन्दी](pl-AI-AGENTS) · [Bahasa Indonesia](pl-AI-AGENTS) · [Italiano](pl-AI-AGENTS) · [日本語](pl-AI-AGENTS) · [한국어](pl-AI-AGENTS) · [Nederlands](pl-AI-AGENTS) · Polski · [Português](pl-AI-AGENTS) · [Русский](pl-AI-AGENTS) · [Svenska](pl-AI-AGENTS) · [ไทย](pl-AI-AGENTS) · [Türkçe](pl-AI-AGENTS) · [Українська](pl-AI-AGENTS) · [Tiếng Việt](pl-AI-AGENTS) · [中文](pl-AI-AGENTS)

---

# Agenci AI

Ten korpus jest zbudowany tak, aby mogły z niego korzystać programy i agenci, a nie tylko czytać go ludzie. Ta strona to kontrakt danych.

## Co otrzymujesz

- **`index.json`** w katalogu głównym repozytorium: maszynowo czytelny manifest mapujący każde urządzenie na jego kanały i najnowszą kompilację każdego z nich, wraz z kluczowymi polami odcisku. To punkt wejścia, przeczytaj go najpierw.
- **`<codename>/<codename>[_<channel>]_<incremental>.prop`**: pełny, scalony `build.prop` dla jednego dokładnego urządzenia i kompilacji. Zwykłe wiersze `key=value`, po jednym na właściwość.
- **Datowane wydania** oznaczone tagiem `build-YYYYMMDD`: każdy `.prop` dołączony osobno, plus `index.json`. Obserwuj wydania, aby otrzymywać powiadomienia o każdej fali.

## Kształt `index.json`

Obiekt JSON kluczowany nazwą kodową urządzenia. Każde urządzenie mapuje kanał (`stable`/`beta`/`canary`) na metadane najnowszej kompilacji:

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

Nazwy pól są stabilne; z czasem mogą pojawić się nowe pola, ale istniejące nie są zmieniane. Zawsze kluczuj po polu `file`, aby zlokalizować `.prop`, nie odtwarzaj ścieżki ręcznie.

## Kształt `.prop`

Każdy `.prop` to **pełny** zestaw właściwości dla tej kompilacji, scalony ze **wszystkich partycji** (system, system_ext, product, vendor, odm oraz obrazów `_dlkm`), plus hasz verified boot `ro.boot.vbmeta.digest`. To zwykły plik właściwości: `key=value`, po jednym na wiersz, komentarze zaczynają się od `#`. Parsuj go jak standardowy `build.prop` Androida.

## Jak korzystać

1. Pobierz `index.json` (surowy z repozytorium lub z zasobu najnowszego wydania).
2. Wybierz potrzebne urządzenie i kanał, odczytaj jego `file`.
3. Pobierz ten `.prop` (surowy z repozytorium lub pasujący zasób wydania).
4. Parsuj wiersze `key=value`; ignoruj wiersze komentarzy.

Preferuj zasoby wydania dla przypiętego, punktowego w czasie zrzutu; preferuj `raw` z repozytorium dla zawsze najnowszego.

## Współtworzenie jako agent

Współtwórcy będący agentami i automatyzacją są mile widziani, obowiązuje ich ten sam próg przeglądu co ludzi. Nie edytuj ręcznie `.prop` ani `index.json` (są one regenerowane); zamiast tego proponuj zmiany w łańcuchu narzędzi. Zobacz [CONTRIBUTING](pl-CONTRIBUTING).

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VictorGabriel7Dev. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
