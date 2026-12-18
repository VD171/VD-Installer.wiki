**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | Polski | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](pl-AI-AGENTS) · [العربية](pl-AI-AGENTS) · [Čeština](pl-AI-AGENTS) · [Deutsch](pl-AI-AGENTS) · [Español](pl-AI-AGENTS) · [فارسی](pl-AI-AGENTS) · [Français](pl-AI-AGENTS) · [हिन्दी](pl-AI-AGENTS) · [Bahasa Indonesia](pl-AI-AGENTS) · [Italiano](pl-AI-AGENTS) · [日本語](pl-AI-AGENTS) · [한국어](pl-AI-AGENTS) · [Nederlands](pl-AI-AGENTS) · Polski · [Português](pl-AI-AGENTS) · [Русский](pl-AI-AGENTS) · [Svenska](pl-AI-AGENTS) · [ไทย](pl-AI-AGENTS) · [Türkçe](pl-AI-AGENTS) · [Українська](pl-AI-AGENTS) · [Tiếng Việt](pl-AI-AGENTS) · [中文](pl-AI-AGENTS)

---

# Agenci AI: bezgłowy kontrakt

VDInstaller jest sterowany jednym kontraktem powłoki. Agent (działający jako root, tak jak WebUI)
wywołuje:

```
sh /data/adb/modules/vdinstaller/scripts/helper.sh <verb> <base64(JSON-args)>
```

i odczytuje dokładnie jeden obiekt JSON na stdout. Powodzenie to `{"ok":true,...}`, niepowodzenie to
`{"ok":false,"code":"ERR_...","message":"..."}`. Długie operacje zwracają `opid`, który odpytujesz. Nie
zeskrobuj WebUI, używaj tego kontraktu.

## Czasowniki

| Czasownik | Argumenty (JSON) | Zwraca |
|---|---|---|
| `version` | - | `{version, versionCode}` |
| `config-get` | - | obiekt konfiguracji |
| `config-set` | dowolne klucze konfiguracji do scalenia | `{saved:true}` |
| `scan` | `{dir}` | `{dir, items:[{name,type,size}]}` (type = apk \| archive) |
| `install` | `{mode, path \| dir, ...options}` | `{opid}` (odłączone) |
| `uninstall` | `{pkg, keep_data?, target_user?}` | `{opid}` (odłączone) |
| `progress` | base64 ciągu opid (nie JSON) | obiekt postępu na żywo, `done:true` po zakończeniu |
| `cancel` | base64 ciągu opid | `{cancelled}` |
| `verifier-status` | - | bieżące ustawienia weryfikatora |
| `verifier-health` | - | `{enable, consent, adb, is_tell}` (`is_tell` oznacza pozostawione ustawienie weryfikatora, które warto przywrócić) |
| `verifier-clean` | - | `{cleaned:true}` (przywraca domyślne ustawienie weryfikatora) |
| `list-ops` | - | `{ops:[{opid, progress}]}` (odłączone operacje nadal działające, do ponownego podłączenia) |
| `list-users` | - | `{users:[{id,name}]}` |
| `hma-hint` | - | `{recommend:true}` |
| `browse` | `{dir?}` (domyślnie /sdcard) | `{dir, parent, entries:[{name,type,size}]}` (type = dir \| apk \| archive) |
| `list-apps` | - | `{apps:[pkg, ...]}` (pakiety innych firm dla skonfigurowanego `target_user`) |
| `list-backups` | - | `{backups:[{name, ts, size, kind, note}]}` (kind = spoof \| prerestore) |
| `spoof-source` | `{pkg}` | `{opid}` (odłączone) |
| `make-system` | `{pkg, priv?, force?}` | `{opid}` (odłączone) |
| `restore-source` | `{backup?}` | `{opid}` (odłączone) |
| `sysmount-status` | - | `{nomount, nm, ksu, live_capable, metamodule}` |
| `sysmount-list` | - | `{mounts:[{package, sub}]}` |
| `sysmount-del` | `{pkg}` | `{removed, found, container_removed}` |
| `sysmount-verify` | - | `{mounts:[{name, sub, ok, issues}]}` |
| `sysmount-migrate` | - | `{migrated}` (liczba przeniesiona ze starego montowania) |
| `sysmount-gc` | - | `{container_removed}` |
| `hma-status` | `{packages:[pkg, ...]}` | `{hma_installed, config, results:[{package, hidden}]}` |
| `history` | `{n?}` (domyślnie 50) | `{entries:[...]}` (ostatnie wiersze dziennika audytu) |
| `sanitize` | - | przycina nieaktualne logi |

> Wewnętrzne czasowniki tylko do rozruchu (takie jak `verifier-restore-boot`, uruchamiane przez `service.sh` przy rozruchu) nie są częścią kontraktu agenta.

## Tryby instalacji

| `mode` | przyjmuje | znaczenie |
|---|---|---|
| `single` | `path` | jeden `.apk` |
| `batch` | `dir` | folder niezależnych plików `.apk`, jedna instalacja każdy |
| `archive` | `path` | zgrupowane archiwum split (`.xapk` / `.apkm` / `.apks` / `.zip`) |
| `splitdir` | `dir` | folder z luźnymi plikami `.apk` splitów jednej aplikacji |

## Opcje (per operacja w argumentach lub utrwalone przez `config-set`)

`spoof_installer` (bool), `spoof_installer_pkg` (string), `deep_spoof` (bool),
`verifier_mode` / `devverif_mode` (`restore` \| `always_on` \| `always_off`),
`grant_all_perms`, `allow_test`, `bypass_low_target_sdk` (bool), `target_user` (int).

## Postęp

Odpytuj `progress` z `opid`. Obiekt niesie `percent`, `phase`
(`starting` / `extracting` / `installing` / `uninstalling` / `mounting` / `spoofing` / `restoring` / `done`), opcjonalny `item`, a po zakończeniu
`done:true` z `result` (single/split), tablicą `results[]` (batch) lub `error`.

## Bariery bezpieczeństwa

- Przełącznik weryfikatora i edycja `packages.xml` są odwracalne i audytowane (`logs/audit.jsonl`).
- `install`/`uninstall` zmieniają stan urządzenia, potwierdź intencję przed wywołaniem, tak jak robi to
  WebUI.
- Nigdy nie zeskrobuj ani nie automatyzuj samego WebUI, tym wspieranym interfejsem jest ten kontrakt.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
