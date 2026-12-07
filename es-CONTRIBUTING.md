**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | Español | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](es-CONTRIBUTING) · [العربية](es-CONTRIBUTING) · [Čeština](es-CONTRIBUTING) · [Deutsch](es-CONTRIBUTING) · Español · [فارسی](es-CONTRIBUTING) · [Français](es-CONTRIBUTING) · [हिन्दी](es-CONTRIBUTING) · [Bahasa Indonesia](es-CONTRIBUTING) · [Italiano](es-CONTRIBUTING) · [日本語](es-CONTRIBUTING) · [한국어](es-CONTRIBUTING) · [Nederlands](es-CONTRIBUTING) · [Polski](es-CONTRIBUTING) · [Português](es-CONTRIBUTING) · [Русский](es-CONTRIBUTING) · [Svenska](es-CONTRIBUTING) · [ไทย](es-CONTRIBUTING) · [Türkçe](es-CONTRIBUTING) · [Українська](es-CONTRIBUTING) · [Tiếng Việt](es-CONTRIBUTING) · [中文](es-CONTRIBUTING)

---

# Contribuir

Las contribuciones son bienvenidas, incidencias, pull requests, traducciones y documentacion. El proyecto
busca ser facil y acogedor para contribuir.

## Contribuidores con IA bienvenidos

Las contribuciones de IA y de agentes son bienvenidas con el mismo nivel de revision que las de cualquier
otra persona. El motor habla JSON sobre un contrato headless (`scripts/helper.sh <verb> <base64(JSON)>`);
consulta [docs/AI-AGENTS.md](es-AI-AGENTS). Usa el contrato, no hagas scraping de la WebUI.

## Reglas de codigo

- **Banner completo por archivo** (SPDX + contactos) al inicio de cada archivo fuente. Nunca uno recortado.
- Codigo, identificadores, logs y comentarios en **ingles**. Comentarios solo cuando aportan algo.
- El shell es **POSIX sh** para el dispositivo (`sh -n` debe pasar, sin bashismos mas alla de `local`, sin dependencia de `jq` en rutas de codigo que deben ejecutarse antes de que el `jq` incluido este en el PATH).
- La WebUI es **JS puro**, sin framework, modo claro y oscuro en toda la interfaz.
- **Nunca** una raya larga ni corta, siempre un guion `-`.
- La compilacion es siempre **release**, nunca debug.
- **Nunca debilites un comportamiento real** para que algo pase, y nunca elimines contenido.

## Traducciones

Las cadenas de la WebUI viven en `module/webroot/lang/<code>.json` (claves planas, base en ingles en
`lang/en.js`), el README tiene un `README.<code>.md` por idioma. Agrega o corrige un idioma y abre un PR.

## Licencia

Al contribuir aceptas que tu contribucion se licencia bajo la GNU AGPL-3.0-or-later.

<!-- doc-footer -->

---

> _Esta documentación se generó con Claude (Anthropic) y la mantiene VD171. Las correcciones y mejoras son bienvenidas, consulta [CONTRIBUTING.md](es-CONTRIBUTING)._
