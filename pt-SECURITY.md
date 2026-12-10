**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | Português | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](pt-SECURITY) · [العربية](pt-SECURITY) · [Čeština](pt-SECURITY) · [Deutsch](pt-SECURITY) · [Español](pt-SECURITY) · [فارسی](pt-SECURITY) · [Français](pt-SECURITY) · [हिन्दी](pt-SECURITY) · [Bahasa Indonesia](pt-SECURITY) · [Italiano](pt-SECURITY) · [日本語](pt-SECURITY) · [한국어](pt-SECURITY) · [Nederlands](pt-SECURITY) · [Polski](pt-SECURITY) · Português · [Русский](pt-SECURITY) · [Svenska](pt-SECURITY) · [ไทย](pt-SECURITY) · [Türkçe](pt-SECURITY) · [Українська](pt-SECURITY) · [Tiếng Việt](pt-SECURITY) · [中文](pt-SECURITY)

---

# Política de segurança

## Escopo

O **Pixel Prop Builder** é um arquivo de dados **públicos**, as propriedades do `build.prop` publicadas pelo Google em suas imagens oficiais de fábrica e OTA, mais a toolchain que as extrai. O repositório não contém segredos, credenciais ou dados privados, e os arquivos `.prop` contêm apenas propriedades de aparelhos publicamente disponíveis.

Questões relevantes para segurança, portanto, limitam-se à **toolchain** (os scripts de extração e o workflow), por exemplo:

- uma dependência ou etapa de tratamento de imagem que possa executar código não confiável durante a extração;
- uma má configuração de workflow que possa vazar um token ou publicar algo não intencional;
- uma preocupação de cadeia de suprimentos em `requirements.sh` ou no(s) submódulo(s).

## Como reportar

Por favor, reporte de forma privada em vez de abrir uma issue pública:

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

Inclua o que você encontrou, como reproduzir e o impacto. Você receberá uma confirmação e, uma vez tratado, crédito no changelog, se desejar.

## Fora do escopo

- O conteúdo dos dados `.prop` em si (são dados públicos do Google).
- Aparelhos que estejam faltando ou desatualizados, isso é uma issue normal, não um reporte de segurança.

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VictorGabriel7Dev. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
