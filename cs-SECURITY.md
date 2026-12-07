**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | Čeština | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](cs-SECURITY) · [العربية](cs-SECURITY) · Čeština · [Deutsch](cs-SECURITY) · [Español](cs-SECURITY) · [فارسی](cs-SECURITY) · [Français](cs-SECURITY) · [हिन्दी](cs-SECURITY) · [Bahasa Indonesia](cs-SECURITY) · [Italiano](cs-SECURITY) · [日本語](cs-SECURITY) · [한국어](cs-SECURITY) · [Nederlands](cs-SECURITY) · [Polski](cs-SECURITY) · [Português](cs-SECURITY) · [Русский](cs-SECURITY) · [Svenska](cs-SECURITY) · [ไทย](cs-SECURITY) · [Türkçe](cs-SECURITY) · [Українська](cs-SECURITY) · [Tiếng Việt](cs-SECURITY) · [中文](cs-SECURITY)

---

# Bezpečnostní zásady

## Model hrozeb v jedné větě

VDInstaller běží jako root a instaluje APK, které si uživatel výslovně zvolí, vypnutí verifikátoru
Play Protect pro instalaci deaktivuje kontrolu malwaru, takže jde o "instalaci bez tření", nikoli
o "bezpečnou instalaci", instalujte pouze APK, kterým důvěřujete.

## Co dělá a co nedělá

- Ve výchozím nastavení obnoví verifikátor balíčků přesně do jeho předchozího stavu (ponechání
  `0`/`1` tam, kde nebylo nic, je samo o sobě prozrazením, proto se opět smaže).
- Nikdy nezasahuje do vašeho nastavení HMA-OSS, skrývání aplikací je doporučení, které provedete sami.
- Úprava zdroje instalace v `packages.xml` zohledňuje ABX, bajt po bajtu zazálohuje živý soubor
  před jakoukoli změnou, provede obousměrný převod pro ověření a při jakémkoli selhání ponechá
  živý soubor nedotčený.
- Přibalené binárky se při buildu stahují z jejich oficiálního upstreamu a nesou `PROVENANCE.json`.

## Hlášení zranitelnosti

Nahlaste ji prosím nejprve soukromě. Uveďte kroky k reprodukci, dotčenou verzi a dopad.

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

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
