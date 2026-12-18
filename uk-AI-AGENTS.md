**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | Українська | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](uk-AI-AGENTS) · [العربية](uk-AI-AGENTS) · [Čeština](uk-AI-AGENTS) · [Deutsch](uk-AI-AGENTS) · [Español](uk-AI-AGENTS) · [فارسی](uk-AI-AGENTS) · [Français](uk-AI-AGENTS) · [हिन्दी](uk-AI-AGENTS) · [Bahasa Indonesia](uk-AI-AGENTS) · [Italiano](uk-AI-AGENTS) · [日本語](uk-AI-AGENTS) · [한국어](uk-AI-AGENTS) · [Nederlands](uk-AI-AGENTS) · [Polski](uk-AI-AGENTS) · [Português](uk-AI-AGENTS) · [Русский](uk-AI-AGENTS) · [Svenska](uk-AI-AGENTS) · [ไทย](uk-AI-AGENTS) · [Türkçe](uk-AI-AGENTS) · Українська · [Tiếng Việt](uk-AI-AGENTS) · [中文](uk-AI-AGENTS)

---

# ШІ-агенти: безголовий контракт

VDInstaller керується одним контрактом оболонки. Агент (що працює як root, як і WebUI) викликає:

```
sh /data/adb/modules/vdinstaller/scripts/helper.sh <verb> <base64(JSON-args)>
```

і читає рівно один об'єкт JSON у stdout. Успіх, це `{"ok":true,...}`, невдача -
`{"ok":false,"code":"ERR_...","message":"..."}`. Довгі операції повертають `opid`, який ви опитуєте.
Не скрапте WebUI, користуйтеся цим контрактом.

## Дієслова

| Дієслово | Аргументи (JSON) | Повертає |
|---|---|---|
| `version` | - | `{version, versionCode}` |
| `config-get` | - | об'єкт конфігурації |
| `config-set` | будь-які ключі конфігурації для злиття | `{saved:true}` |
| `scan` | `{dir}` | `{dir, items:[{name,type,size}]}` (type = apk \| archive) |
| `install` | `{mode, path \| dir, ...options}` | `{opid}` (від'єднано) |
| `uninstall` | `{pkg, keep_data?, target_user?}` | `{opid}` (від'єднано) |
| `progress` | base64 рядка opid (не JSON) | живий об'єкт прогресу, `done:true` після завершення |
| `cancel` | base64 рядка opid | `{cancelled}` |
| `verifier-status` | - | поточні налаштування верифікатора |
| `verifier-health` | - | `{enable, consent, adb, is_tell}` (`is_tell` позначає залишене налаштування верифікатора, яке варто відновити) |
| `verifier-clean` | - | `{cleaned:true}` (відновлює типове налаштування верифікатора) |
| `list-ops` | - | `{ops:[{opid, progress}]}` (відʼєднані операції, які ще виконуються, для повторного підключення) |
| `list-users` | - | `{users:[{id,name}]}` |
| `hma-hint` | - | `{recommend:true}` |
| `browse` | `{dir?}` (типово /sdcard) | `{dir, parent, entries:[{name,type,size}]}` (type = dir \| apk \| archive) |
| `list-apps` | - | `{apps:[pkg, ...]}` (сторонні пакети для налаштованого `target_user`) |
| `list-backups` | - | `{backups:[{name, ts, size, kind, note}]}` (kind = spoof \| prerestore) |
| `spoof-source` | `{pkg}` | `{opid}` (від'єднано) |
| `make-system` | `{pkg, priv?, force?}` | `{opid}` (від'єднано) |
| `restore-source` | `{backup?}` | `{opid}` (від'єднано) |
| `sysmount-status` | - | `{nomount, nm, ksu, live_capable, metamodule}` |
| `sysmount-list` | - | `{mounts:[{package, sub}]}` |
| `sysmount-del` | `{pkg}` | `{removed, found, container_removed}` |
| `sysmount-verify` | - | `{mounts:[{name, sub, ok, issues}]}` |
| `sysmount-migrate` | - | `{migrated}` (кількість, перенесена зі старого монтування) |
| `sysmount-gc` | - | `{container_removed}` |
| `hma-status` | `{packages:[pkg, ...]}` | `{hma_installed, config, results:[{package, hidden}]}` |
| `history` | `{n?}` (типово 50) | `{entries:[...]}` (останні рядки журналу аудиту) |
| `sanitize` | - | очищує застарілі журнали |

> Внутрішні дієслова лише для завантаження (наприклад, `verifier-restore-boot`, який запускає `service.sh` під час завантаження) не є частиною контракту агента.

## Режими встановлення

| `mode` | бере | значення |
|---|---|---|
| `single` | `path` | один `.apk` |
| `batch` | `dir` | тека з незалежними файлами `.apk`, одне встановлення кожного |
| `archive` | `path` | згрупований розділений архів (`.xapk` / `.apkm` / `.apks` / `.zip`) |
| `splitdir` | `dir` | тека з окремими файлами-частинами `.apk` одного застосунку |

## Параметри (на операцію в аргументах або збережені через `config-set`)

`spoof_installer` (bool), `spoof_installer_pkg` (string), `deep_spoof` (bool),
`verifier_mode` / `devverif_mode` (`restore` \| `always_on` \| `always_off`),
`grant_all_perms`, `allow_test`, `bypass_low_target_sdk` (bool), `target_user` (int).

## Прогрес

Опитуйте `progress` за допомогою `opid`. Об'єкт несе `percent`, `phase`
(`starting` / `extracting` / `installing` / `uninstalling` / `mounting` / `spoofing` / `restoring` / `done`), необов'язковий `item`, а після
завершення `done:true` з `result` (single/split), масивом `results[]` (batch) або `error`.

## Запобіжники

- Перемикач верифікатора та редагування `packages.xml` оборотні й аудитовані (`logs/audit.jsonl`).
- `install`/`uninstall` змінюють стан пристрою, підтвердьте намір перед викликом, як це робить WebUI.
- Ніколи не скрапте й не автоматизуйте сам WebUI, цей контракт, підтримувана поверхня.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
