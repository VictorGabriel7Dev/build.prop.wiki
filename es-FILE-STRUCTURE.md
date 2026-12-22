**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | Español | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](es-FILE-STRUCTURE) · [العربية](es-FILE-STRUCTURE) · [Čeština](es-FILE-STRUCTURE) · [Deutsch](es-FILE-STRUCTURE) · Español · [فارسی](es-FILE-STRUCTURE) · [Français](es-FILE-STRUCTURE) · [हिन्दी](es-FILE-STRUCTURE) · [Bahasa Indonesia](es-FILE-STRUCTURE) · [Italiano](es-FILE-STRUCTURE) · [日本語](es-FILE-STRUCTURE) · [한국어](es-FILE-STRUCTURE) · [Nederlands](es-FILE-STRUCTURE) · [Polski](es-FILE-STRUCTURE) · [Português](es-FILE-STRUCTURE) · [Русский](es-FILE-STRUCTURE) · [Svenska](es-FILE-STRUCTURE) · [ไทย](es-FILE-STRUCTURE) · [Türkçe](es-FILE-STRUCTURE) · [Українська](es-FILE-STRUCTURE) · [Tiếng Việt](es-FILE-STRUCTURE) · [中文](es-FILE-STRUCTURE)

---

# Estructura de archivos

Cómo se disponen el corpus y el repositorio.

## Nivel superior

```
build.prop/
├── <codename>/                 # one directory per Pixel device
│   └── <codename>[_<channel>]_<incremental>.prop  (each with a .prop.sig beside it)
├── index.json                  # machine-readable manifest (device -> channel -> latest + recent builds); index.json.sig signs it
├── keyring/                    # raw ed25519 public key for the detached .prop / index.json signatures
├── README.md + README.<lang>.md # 22 languages
├── docs/                       # documentation, mirrored to the Wiki
│   ├── AI-AGENTS.md  DATA-FORMAT.md  FILE-STRUCTURE.md
│   └── <lang>/                 # translations, one directory per language
├── CONTRIBUTING.md  SECURITY.md  CODE_OF_CONDUCT.md  CHANGELOG.md  LICENSE
├── requirements.sh             # install extraction dependencies (apt/pacman/dnf/...)
├── download_latest_ota_build.sh
├── extract_images.sh
├── build_props.sh  collect_prop.sh  util_functions.sh
├── pixel_fullprop.py  pixel_factory.py  gen_index.py
└── .github/
    ├── workflows/              # build.yml (extract+release), ci.yml, wiki-sync.yml
    └── scripts/                # gen-doc-nav.py, gen_wiki.sh, wiki.conf
```

## Los directorios de datos

Cada dispositivo tiene un directorio nombrado por su codename (p. ej. `akita/`, `husky/`). Dentro están los archivos `.prop` de los últimos builds de cada canal:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Se conservan los builds recientes de cada canal (el archivo se acumula). Consulta [DATA-FORMAT](es-DATA-FORMAT) para ver qué contiene un `.prop`.

## El toolchain

Los scripts extraen un `.prop` de las imágenes oficiales de Google, una partición del payload a la vez (bajo consumo de memoria), manejando imágenes EROFS, ext4, sparse y boot/init_boot. `requirements.sh` instala las dependencias. `download_latest_ota_build.sh` obtiene una imagen. `extract_images.sh` produce el `.prop`. `gen_index.py` reconstruye `index.json`. El pipeline se ejecuta automáticamente en `.github/workflows/build.yml`.

## Documentación

`docs/` es la fuente de verdad de la Wiki: las páginas en inglés viven en `docs/*.md`, sus traducciones en `docs/<lang>/`, y la cabecera de navegación más el pie de atribución los genera `.github/scripts/gen-doc-nav.py`. La Wiki se produce a partir de `docs/` mediante `.github/scripts/gen_wiki.sh` y se mantiene sincronizada por `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Esta documentación se generó con Claude (Anthropic) y la mantiene VictorGabriel7Dev. Las correcciones y mejoras son bienvenidas, consulta [CONTRIBUTING.md](es-CONTRIBUTING)._
