**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | Português | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](pt-CONTRIBUTING) · [العربية](pt-CONTRIBUTING) · [Čeština](pt-CONTRIBUTING) · [Deutsch](pt-CONTRIBUTING) · [Español](pt-CONTRIBUTING) · [فارسی](pt-CONTRIBUTING) · [Français](pt-CONTRIBUTING) · [हिन्दी](pt-CONTRIBUTING) · [Bahasa Indonesia](pt-CONTRIBUTING) · [Italiano](pt-CONTRIBUTING) · [日本語](pt-CONTRIBUTING) · [한국어](pt-CONTRIBUTING) · [Nederlands](pt-CONTRIBUTING) · [Polski](pt-CONTRIBUTING) · Português · [Русский](pt-CONTRIBUTING) · [Svenska](pt-CONTRIBUTING) · [ไทย](pt-CONTRIBUTING) · [Türkçe](pt-CONTRIBUTING) · [Українська](pt-CONTRIBUTING) · [Tiếng Việt](pt-CONTRIBUTING) · [中文](pt-CONTRIBUTING)

---

# Contribuindo

Obrigado pelo seu interesse no **Pixel Prop Builder**. Este repositório é um arquivo atualizado automaticamente de dados reais de `build.prop` de Pixel, mais a pequena toolchain que os extrai. Contribuições são bem-vindas, tanto de pessoas quanto de agentes.

## O que este projeto é

Os arquivos `.prop` e o `index.json` são **gerados** a partir das imagens oficiais de fábrica e OTA do Google pelos scripts deste repositório e pelo `.github/workflows/build.yml`. Eles não são escritos à mão. O pipeline mantém o corpus atualizado automaticamente e cria uma release datada (`build-YYYYMMDD`) para cada leva.

## Como ajudar

- **Um aparelho está faltando, errado ou desatualizado?** Abra uma issue com o codename do aparelho e o canal (stable/beta/canary). O arquivo acompanha o que o Google realmente publica, então um aparelho só aparece quando uma imagem está disponível.
- **Melhore a toolchain.** Correções em `requirements.sh`, `download_latest_ota_build.sh`, `extract_images.sh`, `build_props.sh`, `collect_prop.sh`, `pixel_fullprop.py`, `pixel_factory.py` ou `gen_index.py` são bem-vindas: melhor cobertura de gerenciadores de pacotes, tratamento de imagens mais robusto, erros mais claros.
- **Traduções.** O README é distribuído em 22 idiomas e a documentação em `docs/<lang>/`. Mantenha a tradução fiel ao original em inglês e não altere alvos de link, código ou caminhos.

## Regras

- **Não edite arquivos `.prop` ou o `index.json` à mão.** Eles são regenerados. Uma edição manual é sobrescrita na próxima leva. Corrija o extrator.
- **Inglês** para código, comentários e mensagens de commit.
- Mantenha a extração **com baixo consumo de memória e determinística** (uma partição por vez), do jeito que os scripts já funcionam.
- Rode `./requirements.sh` e depois a extração localmente para verificar uma mudança na toolchain antes de abrir um PR.

## IA e agentes

Contribuidores que sejam agentes são bem-vindos, submetidos ao mesmo nível de revisão que os humanos. O `index.json` é um contrato legível por máquina e cada `.prop` é um arquivo simples de chave/valor. Veja [`docs/AI-AGENTS.md`](pt-AI-AGENTS) para o contrato de dados.

## Licença

Ao contribuir, você concorda que sua contribuição é licenciada sob a **GNU GPL-3.0-or-later** do projeto.

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VictorGabriel7Dev. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
