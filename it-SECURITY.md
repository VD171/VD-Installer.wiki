**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | Italiano | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](it-SECURITY) · [العربية](it-SECURITY) · [Čeština](it-SECURITY) · [Deutsch](it-SECURITY) · [Español](it-SECURITY) · [فارسی](it-SECURITY) · [Français](it-SECURITY) · [हिन्दी](it-SECURITY) · [Bahasa Indonesia](it-SECURITY) · Italiano · [日本語](it-SECURITY) · [한국어](it-SECURITY) · [Nederlands](it-SECURITY) · [Polski](it-SECURITY) · [Português](it-SECURITY) · [Русский](it-SECURITY) · [Svenska](it-SECURITY) · [ไทย](it-SECURITY) · [Türkçe](it-SECURITY) · [Українська](it-SECURITY) · [Tiếng Việt](it-SECURITY) · [中文](it-SECURITY)

---

# Politica di Sicurezza

## Modello di minaccia in una riga

VDInstaller viene eseguito come root e installa gli APK che l'utente sceglie esplicitamente, disattivare
il Play Protect verifier per un'installazione disabilita una scansione malware, quindi e
"frictionless install", non "safe install", installa solo gli APK di cui ti fidi.

## Cosa fa e cosa non fa

- Per impostazione predefinita ripristina il package verifier al suo esatto stato precedente (lasciare uno `0`/`1` dove non ce n'era alcuno e di per se un tell, quindi viene eliminato di nuovo).
- Non tocca mai la tua configurazione HMA-OSS, nascondere le app e una raccomandazione su cui agisci tu stesso.
- La modifica dell'install-source di `packages.xml` e ABX-aware, esegue un backup byte-exact del file live prima di qualsiasi modifica, effettua un round-trip per validare, e lascia il file live intatto in caso di qualsiasi errore.
- I binary inclusi vengono recuperati durante la build dal loro upstream ufficiale e portano con se un `PROVENANCE.json`.

## Segnalare una vulnerabilita

Si prega di segnalare prima in privato. Includi i passaggi per riprodurre, la versione interessata e l'impatto.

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

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VD171. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
