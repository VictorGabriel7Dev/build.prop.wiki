**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | 日本語 | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](ja-SECURITY) · [العربية](ja-SECURITY) · [Čeština](ja-SECURITY) · [Deutsch](ja-SECURITY) · [Español](ja-SECURITY) · [فارسی](ja-SECURITY) · [Français](ja-SECURITY) · [हिन्दी](ja-SECURITY) · [Bahasa Indonesia](ja-SECURITY) · [Italiano](ja-SECURITY) · 日本語 · [한국어](ja-SECURITY) · [Nederlands](ja-SECURITY) · [Polski](ja-SECURITY) · [Português](ja-SECURITY) · [Русский](ja-SECURITY) · [Svenska](ja-SECURITY) · [ไทย](ja-SECURITY) · [Türkçe](ja-SECURITY) · [Українська](ja-SECURITY) · [Tiếng Việt](ja-SECURITY) · [中文](ja-SECURITY)

---

# セキュリティポリシー

## 適用範囲

**Pixel Prop Builder** は、**公開**データ、すなわち Google が公式のファクトリーイメージと OTA イメージで公開している `build.prop` プロパティと、それを抽出するツールチェーンのアーカイブです。リポジトリには秘密情報、認証情報、プライベートなデータは一切含まれず、`.prop` ファイルには一般に公開されているデバイスプロパティのみが含まれます。

したがって、セキュリティに関わる問題は**ツールチェーン**（抽出スクリプトとワークフロー）に限られます。例えば：

- 抽出中に信頼できないコードを実行しうる依存関係やイメージ処理のステップ。
- トークンを漏洩させたり、意図しないものを公開したりしうるワークフローの設定ミス。
- `requirements.sh` やサブモジュールにおけるサプライチェーン上の懸念。

## 報告

公開 issue を立てるのではなく、非公開で報告してください：

- **E-mail:** contato@victorgabriel.dev
- **Telegram:** [@VictorGabriel_Dev](https://t.me/VictorGabriel_Dev)

見つけた内容、再現手順、影響を含めてください。受領の連絡を差し上げ、対応後にはご希望があれば changelog でクレジットします。

## 適用範囲外

- `.prop` データそのものの内容（公開された Google のデータです）。
- デバイスが欠けている、または古いこと。これは通常の issue であり、セキュリティ報告ではありません。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VictorGabriel7Dev によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
