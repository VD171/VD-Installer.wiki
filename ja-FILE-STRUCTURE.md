**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | 日本語 | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](ja-FILE-STRUCTURE) · [العربية](ja-FILE-STRUCTURE) · [Čeština](ja-FILE-STRUCTURE) · [Deutsch](ja-FILE-STRUCTURE) · [Español](ja-FILE-STRUCTURE) · [فارسی](ja-FILE-STRUCTURE) · [Français](ja-FILE-STRUCTURE) · [हिन्दी](ja-FILE-STRUCTURE) · [Bahasa Indonesia](ja-FILE-STRUCTURE) · [Italiano](ja-FILE-STRUCTURE) · 日本語 · [한국어](ja-FILE-STRUCTURE) · [Nederlands](ja-FILE-STRUCTURE) · [Polski](ja-FILE-STRUCTURE) · [Português](ja-FILE-STRUCTURE) · [Русский](ja-FILE-STRUCTURE) · [Svenska](ja-FILE-STRUCTURE) · [ไทย](ja-FILE-STRUCTURE) · [Türkçe](ja-FILE-STRUCTURE) · [Українська](ja-FILE-STRUCTURE) · [Tiếng Việt](ja-FILE-STRUCTURE) · [中文](ja-FILE-STRUCTURE)

---

# ファイル構成

```
module/                         flashable module root (module.prop at the top of the zip)
├── module.prop                 id/name/version/author/updateJson
├── customize.sh                flash hook: per-ABI prune, .sha256 gate, config seed, reboot-free activation
├── service.sh                  boot: VDLU flashless-update check (detached, no-op without a feed)
├── uninstall.sh                cleanup of transient state (keeps config)
├── update.json                 version + zipUrl for the in-app updater
├── META-INF/.../update-binary  Magisk/KernelSU installer stub
├── .vd/sha256-gate.sh          vendored flash-time integrity gate (aborts on mismatch)
├── scripts/
│   ├── common.sh               shared library: ABI/PATH, pm/dumpsys/fw wrappers, JSON+jq, ABX xml_edit
│   ├── helper.sh               WebUI JSON contract (verbs; long ops detach + opid)
│   └── worker.sh               detached install engine (4 modes, verifier toggle, install-source spoof, session API)
├── webroot/                    the WebUI
│   ├── index.html scripts.js styles.css config.json i18n.js
│   ├── lang/en.js + <code>.json    22-language strings
│   └── assets/logo-icon.svg
├── bin/<abi>/                  jq + abx2xml/xml2abx (+ lib/) + PROVENANCE.json   [built by CI, 4 ABIs]
└── vdlu/                       vendored VDLiveUpdate engine (update.sh, vdlu-verify, verify/<abi>, keyring)
docs/                           these guides (AI-AGENTS, ARCHITECTURE, BINARIES, FILE-STRUCTURE, USER-GUIDE)
.github/
├── workflows/                  VD-Installer.yml (release), ci.yml, wiki-sync.yml, bin-refresh.yml
└── scripts/                    build_bin.sh, version.sh, gen-sha256.sh, gen-doc-nav.py, gen_wiki.sh, vdlu-pack
README.md + README.<code>.md    22 languages
CHANGELOG.md CONTRIBUTING.md SECURITY.md CODE_OF_CONDUCT.md LICENSE
```

ランタイム状態は、モジュールディレクトリの外にある `/data/adb/vdinstaller/`（config、ログ、staging）に
あるので、更新後も残ります。

## どこから始めるか

- エンジンを理解するには、`scripts/common.sh` を読んでから `scripts/worker.sh` を読みます。
- UI を理解するには、`webroot/index.html` と `webroot/scripts.js` を読みます。
- 自動化するには、[AI-AGENTS](ja-AI-AGENTS)（`helper.sh` の JSON コントラクト）を読みます。
- どう組み合わさるかについては、[ARCHITECTURE](ja-ARCHITECTURE) を読みます。

## ドキュメント

- [USER-GUIDE](ja-USER-GUIDE), インストール、モード、オプション、トラブルシューティング。
- [ARCHITECTURE](ja-ARCHITECTURE), WebUI、helper、worker がどう組み合わさるか。
- [BINARIES](ja-BINARIES), 同梱バイナリ、来歴、監査。
- [AI-AGENTS](ja-AI-AGENTS), ヘッドレスの JSON コントラクト。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VD171 によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
