**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | Čeština | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](cs-CONTRIBUTING) · [العربية](cs-CONTRIBUTING) · Čeština · [Deutsch](cs-CONTRIBUTING) · [Español](cs-CONTRIBUTING) · [فارسی](cs-CONTRIBUTING) · [Français](cs-CONTRIBUTING) · [हिन्दी](cs-CONTRIBUTING) · [Bahasa Indonesia](cs-CONTRIBUTING) · [Italiano](cs-CONTRIBUTING) · [日本語](cs-CONTRIBUTING) · [한국어](cs-CONTRIBUTING) · [Nederlands](cs-CONTRIBUTING) · [Polski](cs-CONTRIBUTING) · [Português](cs-CONTRIBUTING) · [Русский](cs-CONTRIBUTING) · [Svenska](cs-CONTRIBUTING) · [ไทย](cs-CONTRIBUTING) · [Türkçe](cs-CONTRIBUTING) · [Українська](cs-CONTRIBUTING) · [Tiếng Việt](cs-CONTRIBUTING) · [中文](cs-CONTRIBUTING)

---

# Přispívání

Děkujeme za váš zájem o **Pixel Prop Builder**. Tento repozitář je automaticky aktualizovaný archiv skutečných dat `build.prop` pro Pixel plus malá sada nástrojů, která je extrahuje. Příspěvky jsou vítány, od lidí i od agentů.

## Co tento projekt je

Soubory `.prop` a `index.json` jsou **generovány** z oficiálních továrních a OTA obrazů Googlu skripty v tomto repozitáři a pomocí `.github/workflows/build.yml`. Nejsou psány ručně. Pipeline automaticky udržuje korpus aktuální a pro každou vlnu vytváří datované vydání (`build-YYYYMMDD`).

## Jak pomoci

- **Chybí zařízení, je chybné nebo zastaralé?** Založte issue s kódovým názvem zařízení a kanálem (stable/beta/canary). Archiv sleduje to, co Google skutečně publikuje, takže zařízení se objeví až poté, co je obraz k dispozici.
- **Vylepšete sadu nástrojů.** Opravy `requirements.sh`, `download_latest_ota_build.sh`, `extract_images.sh`, `build_props.sh`, `collect_prop.sh`, `pixel_fullprop.py`, `pixel_factory.py` nebo `gen_index.py` jsou vítány: lepší pokrytí správců balíčků, robustnější zpracování obrazů, srozumitelnější chyby.
- **Překlady.** README je dodáváno ve 22 jazycích a dokumentace v `docs/<lang>/`. Udržujte překlad věrný anglickému zdroji a nesahejte na cíle odkazů, kód ani cesty.

## Pravidla

- **Neupravujte soubory `.prop` ani `index.json` ručně.** Jsou generovány. Ruční úprava je při další vlně přepsána. Opravte místo toho extraktor.
- **Angličtina** pro kód, komentáře a commit zprávy.
- Udržujte extrakci **nízkopaměťovou a deterministickou** (jeden oddíl po druhém), tak jak skripty již fungují.
- Před otevřením PR spusťte lokálně `./requirements.sh` a poté extrakci, abyste ověřili změnu v sadě nástrojů.

## AI a agenti

Přispěvatelé z řad agentů jsou vítáni, platí pro ně stejná laťka recenze jako pro lidi. `index.json` je strojově čitelný kontrakt a každý `.prop` je prostý soubor klíč/hodnota. Datový kontrakt najdete v [`docs/AI-AGENTS.md`](cs-AI-AGENTS).

## Licence

Přispěním souhlasíte s tím, že váš příspěvek je licencován pod projektovou **GNU GPL-3.0-or-later**.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VictorGabriel7Dev. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
