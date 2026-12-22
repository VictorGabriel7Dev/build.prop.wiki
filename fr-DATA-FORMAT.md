**Languages:** [English](DATA-FORMAT) | [العربية](ar-DATA-FORMAT) | [Čeština](cs-DATA-FORMAT) | [Deutsch](de-DATA-FORMAT) | [Español](es-DATA-FORMAT) | [فارسی](fa-DATA-FORMAT) | Français | [हिन्दी](hi-DATA-FORMAT) | [Bahasa Indonesia](id-DATA-FORMAT) | [Italiano](it-DATA-FORMAT) | [日本語](ja-DATA-FORMAT) | [한국어](ko-DATA-FORMAT) | [Nederlands](nl-DATA-FORMAT) | [Polski](pl-DATA-FORMAT) | [Português](pt-DATA-FORMAT) | [Русский](ru-DATA-FORMAT) | [Svenska](sv-DATA-FORMAT) | [ไทย](th-DATA-FORMAT) | [Türkçe](tr-DATA-FORMAT) | [Українська](uk-DATA-FORMAT) | [Tiếng Việt](vi-DATA-FORMAT) | [中文](zh-DATA-FORMAT)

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

> **Languages:** [English](fr-DATA-FORMAT) · [العربية](fr-DATA-FORMAT) · [Čeština](fr-DATA-FORMAT) · [Deutsch](fr-DATA-FORMAT) · [Español](fr-DATA-FORMAT) · [فارسی](fr-DATA-FORMAT) · Français · [हिन्दी](fr-DATA-FORMAT) · [Bahasa Indonesia](fr-DATA-FORMAT) · [Italiano](fr-DATA-FORMAT) · [日本語](fr-DATA-FORMAT) · [한국어](fr-DATA-FORMAT) · [Nederlands](fr-DATA-FORMAT) · [Polski](fr-DATA-FORMAT) · [Português](fr-DATA-FORMAT) · [Русский](fr-DATA-FORMAT) · [Svenska](fr-DATA-FORMAT) · [ไทย](fr-DATA-FORMAT) · [Türkçe](fr-DATA-FORMAT) · [Українська](fr-DATA-FORMAT) · [Tiếng Việt](fr-DATA-FORMAT) · [中文](fr-DATA-FORMAT)

---

# Format des données

Ce que signifie chaque élément du corpus.

## Les fichiers `.prop`

Chaque `<codename>/<codename>[_<channel>]_<incremental>.prop` est le `build.prop` **complet** pour un appareil et un build précis, au format de propriétés Android standard :

- `key=value`, une propriété par ligne.
- Les lignes commençant par `#` sont des commentaires (seulement la bannière d'en-tête).
- Les propriétés sont **fusionnées depuis toutes les partitions** : system, system_ext, product, vendor, odm et les images `_dlkm`. Un vrai appareil compose son `build.prop` à partir de toutes celles-ci. Le corpus reproduit cette vue composée.
- Le hash du verified boot est inclus sous **`ro.boot.vbmeta.digest`** (SHA-256 en hexadécimal minuscule du `vbmeta` de l'appareil), aux côtés des propriétés.
- Le décompte est typiquement d'environ 300-390 propriétés par build.

Le canal est encodé dans le nom de fichier : pas d'infixe = stable, `_beta_` = beta, `_canary_` = canary. L'`<incremental>` est le numéro de build incrémental de Google.

## `index.json`

Un manifeste lisible par machine à la racine du dépôt. Le `devices` de premier niveau est la liste triée des codenames. Chaque codename porte des métadonnées matérielles (`model`, `soc`, `first_api_level`) et une map `channels`. Chaque canal (`release`, `beta`, `canary`) décrit son build le plus récent et liste les récents :

| Champ | Signification |
|---|---|
| `model` | Nom commercial (p. ex. `Pixel 8a`). Niveau appareil. |
| `soc` | System-on-chip. Niveau appareil. |
| `first_api_level` | `ro.product.first_api_level` (l'API avec laquelle l'appareil a été lancé). Niveau appareil. |
| `latest` | Chemin relatif au dépôt vers le `.prop` le plus récent du canal. Équivaut à `builds[0].prop`. |
| `build` | ID du build le plus récent (p. ex. `BP31.250610.004`). |
| `incremental` | Numéro de build incrémental du build le plus récent. |
| `security_patch` | `ro.build.version.security_patch` du build le plus récent. |
| `android` | Version d'Android du build le plus récent. |
| `vbmeta_digest` | Le `ro.boot.vbmeta.digest` du build le plus récent. |
| `source` | Pipeline qui a produit le corpus validé (`ci` ou `seed`). |
| `builds` | Builds récents du canal, le plus récent d'abord (jusqu'à 8). Chaque entrée : `prop` (chemin `.prop` relatif au dépôt), `build`, `incremental`, `security_patch`, `android`, `vbmeta_digest`. |

Les noms de champs existants sont stables. De nouveaux champs peuvent être ajoutés, aucun n'est renommé.

## Releases

Chaque vague de données est une release taguée `build-YYYYMMDD`, avec chaque `.prop` joint individuellement plus l'`index.json`. Utilisez une release pour un instantané figé, ou le `raw` du dépôt pour toujours le plus récent.

## Signatures

Chaque `.prop` et `index.json` possède une signature détachée à côté de lui dans `<path>.sig` : une ligne, `fp-victorgabriel7dev-buildprop-v1:<base64>`, où le base64 est une signature Ed25519 sur le SHA-256 en hex minuscule des octets du fichier. La clé publique est publiée en brut (32 octets) dans `keyring/fp-victorgabriel7dev-buildprop-v1.pub`, de sorte que le feed se vérifie de lui-même : recalculez le SHA-256 en hex du fichier, décodez le `.sig` depuis le base64 et vérifiez-le contre cette clé avec n'importe quel vérificateur Ed25519. Un consommateur qui impose les signatures récupère `<path>.sig` à côté de chaque fichier et rejette en cas de non-correspondance ou de signature manquante.

## Source de vérité

Tout est extrait des images officielles d'usine et OTA de Google ([Google Android Images](https://developers.google.com/android/images), [pages OTA Beta](https://developer.android.com/about/versions/17/download-ota)). Rien n'est écrit à la main. Voir [FILE-STRUCTURE](fr-FILE-STRUCTURE) pour la façon dont c'est organisé et [AI-AGENTS](fr-AI-AGENTS) pour le contrat de consommation.

<!-- doc-footer -->

---

> _Cette documentation a été générée avec Claude (Anthropic) et est maintenue par VictorGabriel7Dev. Les corrections et améliorations sont les bienvenues, voir [CONTRIBUTING.md](fr-CONTRIBUTING)._
