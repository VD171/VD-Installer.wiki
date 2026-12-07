**Languages:** [English](BINARIES) | [العربية](ar-BINARIES) | [Čeština](cs-BINARIES) | [Deutsch](de-BINARIES) | [Español](es-BINARIES) | [فارسی](fa-BINARIES) | [Français](fr-BINARIES) | [हिन्दी](hi-BINARIES) | [Bahasa Indonesia](id-BINARIES) | [Italiano](it-BINARIES) | [日本語](ja-BINARIES) | [한국어](ko-BINARIES) | [Nederlands](nl-BINARIES) | [Polski](pl-BINARIES) | [Português](pt-BINARIES) | [Русский](ru-BINARIES) | [Svenska](sv-BINARIES) | [ไทย](th-BINARIES) | [Türkçe](tr-BINARIES) | Українська | [Tiếng Việt](vi-BINARIES) | [中文](zh-BINARIES)

---

<!--
  ======================================================================
   VD INSTALLER  ::  frictionless root sideload installer
   Install sideload APKs as root (single/batch/split), no friction: KernelSU/APatch/Magisk WebUI.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Installer
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Installer.4809504/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](uk-BINARIES) · [العربية](uk-BINARIES) · [Čeština](uk-BINARIES) · [Deutsch](uk-BINARIES) · [Español](uk-BINARIES) · [فارسی](uk-BINARIES) · [Français](uk-BINARIES) · [हिन्दी](uk-BINARIES) · [Bahasa Indonesia](uk-BINARIES) · [Italiano](uk-BINARIES) · [日本語](uk-BINARIES) · [한국어](uk-BINARIES) · [Nederlands](uk-BINARIES) · [Polski](uk-BINARIES) · [Português](uk-BINARIES) · [Русский](uk-BINARIES) · [Svenska](uk-BINARIES) · [ไทย](uk-BINARIES) · [Türkçe](uk-BINARIES) · Українська · [Tiếng Việt](uk-BINARIES) · [中文](uk-BINARIES)

---

# Вбудовані бінарники: походження та аудит

## Принципи

- Нічого непрозорого не постачається. Кожен вбудований бінарник отримується **під час збирання з його
  офіційного upstream**, ніколи не витягується з пристрою, і кожен файл несе sha256, щоб корисне
  навантаження можна було відтворити.
- Бінарники вбудовуються для **всіх чотирьох ABI** (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`);
  інсталятор прошивання обрізає до одного ABI пристрою.
- Вони працюють автономно: замикання спільних бібліотек кожного бінарника постачається поруч, а рушій
  задає `LD_LIBRARY_PATH` на вбудовану `lib/`, тож залежності від встановленого Termux немає.

## Що постачається і звідки

| Бінарник | Звідки | Навіщо |
|---|---|---|
| `jq` (+ `lib/`) | репозиторій пакетів Termux (`packages.termux.dev/apt`), офіційний `.deb` | рушій спілкується JSON, `jq` розбирає аргументи й будує відповіді. |
| `abx2xml` / `xml2abx` | реліз [rhythmcache/android-xml-converter](https://github.com/rhythmcache/android-xml-converter) | декодувати/кодувати двійковий XML Android (ABX) для підробки джерела встановлення в `packages.xml`, коли на пристрої немає `/system/bin/abx2xml` (до A12). Власний конвертер пристрою має пріоритет, коли він присутній. |
| `vdlu/verify/<abi>/ed25519-mini` | канонічний рушій [VDLiveUpdate](https://github.com/VD171/VDLiveUpdate) | перевірити підпис ed25519 на оновленнях без прошивання (VDLU), без OpenSSL. |

Крок збирання, `.github/scripts/build_bin.sh`: він розв'язує пакет Termux плюс його транзитивні
залежності, розпаковує `.deb`-и, копіює потрібні бінарники й замикання спільних бібліотек, потрібне
кожному з них (розв'язане за допомогою `readelf`), потім отримує автономний конвертер ABX.

## Маніфест на пристрої: `PROVENANCE.json`

Кожна `bin/<abi>/` несе `PROVENANCE.json`, що перелічує кожен постачений файл (шлях, розмір, sha256) і
upstream-джерело кожного (пакет, версія, URL, sha256 архіву). Він переживає обрізання ABI на пристрої,
тож слід аудиту постачається разом із самим модулем.

## Як перевірити

1. Відкрийте `bin/<abi>/PROVENANCE.json` на пристрої або у прошивному zip.
2. Знову отримайте кожне закріплене джерело за URL, який він записує.
3. Розпакуйте й порівняйте sha256 кожного файлу з маніфестом.

Прошивний zip додатково несе супутник `.sha256` поруч із кожним постаченим файлом, `customize.sh`
перевіряє їх під час прошивання і **перериває** роботу за будь-якої невідповідності (пошкоджений або
обрізаний zip).

## Звітування

Знайшли невідповідність або занепокоєння щодо походження? Повідомте приватно, див.
[SECURITY.md](uk-SECURITY).

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
