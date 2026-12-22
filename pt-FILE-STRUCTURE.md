**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | Português | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](pt-FILE-STRUCTURE) · [العربية](pt-FILE-STRUCTURE) · [Čeština](pt-FILE-STRUCTURE) · [Deutsch](pt-FILE-STRUCTURE) · [Español](pt-FILE-STRUCTURE) · [فارسی](pt-FILE-STRUCTURE) · [Français](pt-FILE-STRUCTURE) · [हिन्दी](pt-FILE-STRUCTURE) · [Bahasa Indonesia](pt-FILE-STRUCTURE) · [Italiano](pt-FILE-STRUCTURE) · [日本語](pt-FILE-STRUCTURE) · [한국어](pt-FILE-STRUCTURE) · [Nederlands](pt-FILE-STRUCTURE) · [Polski](pt-FILE-STRUCTURE) · Português · [Русский](pt-FILE-STRUCTURE) · [Svenska](pt-FILE-STRUCTURE) · [ไทย](pt-FILE-STRUCTURE) · [Türkçe](pt-FILE-STRUCTURE) · [Українська](pt-FILE-STRUCTURE) · [Tiếng Việt](pt-FILE-STRUCTURE) · [中文](pt-FILE-STRUCTURE)

---

# Estrutura de arquivos

Como o corpus e o repositório são organizados.

## Nível superior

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

## Os diretórios de dados

Cada aparelho tem um diretório com o nome do seu codename (ex.: `akita/`, `husky/`). Dentro estão os arquivos `.prop` dos últimos builds de cada canal:

- `<codename>_<incremental>.prop`, stable
- `<codename>_beta_<incremental>.prop`, beta
- `<codename>_canary_<incremental>.prop`, canary

Os builds recentes de cada canal são mantidos (o arquivo se acumula). Veja [DATA-FORMAT](pt-DATA-FORMAT) para saber o que um `.prop` contém.

## A toolchain

Os scripts extraem um `.prop` das imagens oficiais do Google, uma partição de payload por vez (baixo consumo de memória), lidando com imagens EROFS, ext4, sparse e boot/init_boot. O `requirements.sh` instala as dependências. o `download_latest_ota_build.sh` baixa uma imagem. o `extract_images.sh` produz o `.prop`. O `gen_index.py` reconstrói o `index.json`. O pipeline roda automaticamente em `.github/workflows/build.yml`.

## Documentação

`docs/` é a fonte da verdade da Wiki: as páginas em inglês ficam em `docs/*.md`, suas traduções em `docs/<lang>/`, e o cabeçalho de navegação mais o rodapé de atribuição são gerados por `.github/scripts/gen-doc-nav.py`. A Wiki é produzida a partir de `docs/` pelo `.github/scripts/gen_wiki.sh` e mantida em sincronia por `.github/workflows/wiki-sync.yml`.

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VictorGabriel7Dev. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
