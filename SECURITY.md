**Languages:** English | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** English · [العربية](SECURITY) · [Čeština](SECURITY) · [Deutsch](SECURITY) · [Español](SECURITY) · [فارسی](SECURITY) · [Français](SECURITY) · [हिन्दी](SECURITY) · [Bahasa Indonesia](SECURITY) · [Italiano](SECURITY) · [日本語](SECURITY) · [한국어](SECURITY) · [Nederlands](SECURITY) · [Polski](SECURITY) · [Português](SECURITY) · [Русский](SECURITY) · [Svenska](SECURITY) · [ไทย](SECURITY) · [Türkçe](SECURITY) · [Українська](SECURITY) · [Tiếng Việt](SECURITY) · [中文](SECURITY)

---

# Security Policy

## Threat model in one line

VDInstaller runs as root and installs APKs the user explicitly chooses, turning the Play Protect
verifier off for an install disables a malware scan, so it is "frictionless install", not "safe
install", install only APKs you trust.

## What it does and does not do

- It restores the package verifier to its exact prior state by default (leaving a `0`/`1` where
  there was none is itself a tell, so it is deleted again).
- It never touches your HMA-OSS setup, hiding apps is a recommendation you act on yourself.
- The `packages.xml` install-source edit is ABX-aware, backs up the live file byte-exact before
  any change, round-trips to validate, and leaves the live file untouched on any failure.
- Bundled binaries are fetched at build from their official upstream and carry a `PROVENANCE.json`.

## Reporting a vulnerability

Please report privately first. Include steps to reproduce, affected version, and impact.

- Telegram       : [@VD_Priv8](https://t.me/VD_Priv8)
- Channel        : [@Priv8_VD](https://t.me/Priv8_VD)
- Discord        : [@VD.Priv8](https://discord.com/users/1296831918989639721)
- E-mail         : vd.priv8@pm.me
- Site           : https://vd171.ru
- Site           : https://vd.priv8.ru
- Site           : https://vd171.github.io/VD-Modules/
- GitHub         : [@VD171](https://github.com/VD171)
- XDA-Developers : [@VD171](https://xdaforums.com/m/vd171.4699873/)

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
