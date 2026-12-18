**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | Svenska | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](sv-AI-AGENTS) · [العربية](sv-AI-AGENTS) · [Čeština](sv-AI-AGENTS) · [Deutsch](sv-AI-AGENTS) · [Español](sv-AI-AGENTS) · [فارسی](sv-AI-AGENTS) · [Français](sv-AI-AGENTS) · [हिन्दी](sv-AI-AGENTS) · [Bahasa Indonesia](sv-AI-AGENTS) · [Italiano](sv-AI-AGENTS) · [日本語](sv-AI-AGENTS) · [한국어](sv-AI-AGENTS) · [Nederlands](sv-AI-AGENTS) · [Polski](sv-AI-AGENTS) · [Português](sv-AI-AGENTS) · [Русский](sv-AI-AGENTS) · Svenska · [ไทย](sv-AI-AGENTS) · [Türkçe](sv-AI-AGENTS) · [Українська](sv-AI-AGENTS) · [Tiếng Việt](sv-AI-AGENTS) · [中文](sv-AI-AGENTS)

---

# AI-agenter: det huvudlösa kontraktet

VDInstaller styrs av ett enda skalkontrakt. En agent (som körs som root, precis som WebUI) anropar:

```
sh /data/adb/modules/vdinstaller/scripts/helper.sh <verb> <base64(JSON-args)>
```

och läser exakt ett JSON-objekt på stdout. Framgång är `{"ok":true,...}`, fel är
`{"ok":false,"code":"ERR_...","message":"..."}`. Långa operationer returnerar ett `opid` som du
pollar. Skrapa inte WebUI, använd det här kontraktet.

## Verb

| Verb | Argument (JSON) | Returnerar |
|---|---|---|
| `version` | - | `{version, versionCode}` |
| `config-get` | - | config-objektet |
| `config-set` | valfria config-nycklar att slå samman | `{saved:true}` |
| `scan` | `{dir}` | `{dir, items:[{name,type,size}]}` (type = apk \| archive) |
| `install` | `{mode, path \| dir, ...options}` | `{opid}` (frikopplad) |
| `uninstall` | `{pkg, keep_data?, target_user?}` | `{opid}` (frikopplad) |
| `progress` | base64 av opid-strängen (inte JSON) | det live förloppsobjektet, `done:true` när klart |
| `cancel` | base64 av opid-strängen | `{cancelled}` |
| `verifier-status` | - | de aktuella verifierarinställningarna |
| `verifier-health` | - | `{enable, consent, adb, is_tell}` (`is_tell` flaggar en kvarbliven verifierarinställning som är värd att återställa) |
| `verifier-clean` | - | `{cleaned:true}` (återställer verifierarens fabriksstandard) |
| `list-ops` | - | `{ops:[{opid, progress}]}` (frikopplade operationer som fortfarande körs, för att återkoppla) |
| `list-users` | - | `{users:[{id,name}]}` |
| `hma-hint` | - | `{recommend:true}` |
| `browse` | `{dir?}` (standard /sdcard) | `{dir, parent, entries:[{name,type,size}]}` (type = dir \| apk \| archive) |
| `list-apps` | - | `{apps:[pkg, ...]}` (tredjepartspaket för den konfigurerade `target_user`) |
| `list-backups` | - | `{backups:[{name, ts, size, kind, note}]}` (kind = spoof \| prerestore) |
| `spoof-source` | `{pkg}` | `{opid}` (frikopplad) |
| `make-system` | `{pkg, priv?, force?}` | `{opid}` (frikopplad) |
| `restore-source` | `{backup?}` | `{opid}` (frikopplad) |
| `sysmount-status` | - | `{nomount, nm, ksu, live_capable, metamodule}` |
| `sysmount-list` | - | `{mounts:[{package, sub}]}` |
| `sysmount-del` | `{pkg}` | `{removed, found, container_removed}` |
| `sysmount-verify` | - | `{mounts:[{name, sub, ok, issues}]}` |
| `sysmount-migrate` | - | `{migrated}` (antal flyttade från den gamla monteringen) |
| `sysmount-gc` | - | `{container_removed}` |
| `hma-status` | `{packages:[pkg, ...]}` | `{hma_installed, config, results:[{package, hidden}]}` |
| `history` | `{n?}` (standard 50) | `{entries:[...]}` (senaste raderna i granskningsloggen) |
| `sanitize` | - | rensar inaktuella loggar |

> Interna verb enbart för uppstart (som `verifier-restore-boot`, som körs av `service.sh` vid uppstart) ingår inte i agentkontraktet.

## Installationslägen

| `mode` | tar | betydelse |
|---|---|---|
| `single` | `path` | en `.apk` |
| `batch` | `dir` | en mapp med fristående `.apk`-filer, en installation var |
| `archive` | `path` | ett grupperat delat arkiv (`.xapk` / `.apkm` / `.apks` / `.zip`) |
| `splitdir` | `dir` | en mapp med de lösa delade `.apk`-filerna för en app |

## Alternativ (per operation i argumenten, eller bevarade via `config-set`)

`spoof_installer` (bool), `spoof_installer_pkg` (sträng), `deep_spoof` (bool),
`verifier_mode` / `devverif_mode` (`restore` \| `always_on` \| `always_off`),
`grant_all_perms`, `allow_test`, `bypass_low_target_sdk` (bool), `target_user` (int).

## Förlopp

Polla `progress` med `opid`. Objektet bär `percent`, `phase`
(`starting` / `extracting` / `installing` / `uninstalling` / `mounting` / `spoofing` / `restoring` / `done`), ett valfritt `item`, och vid
slutförande `done:true` med ett `result` (single/split), en `results[]`-array (batch), eller ett
`error`.

## Säkerhetsräcken

- Verifierarväxeln och redigeringen av `packages.xml` är reversibla och granskade (`logs/audit.jsonl`).
- `install`/`uninstall` ändrar enhetens tillstånd, bekräfta avsikten innan anrop, som WebUI gör.
- Skrapa eller automatisera aldrig WebUI själv, det här kontraktet är den stödda ytan.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
