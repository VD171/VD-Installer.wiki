**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | 中文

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

> **Languages:** [English](zh-FILE-STRUCTURE) · [العربية](zh-FILE-STRUCTURE) · [Čeština](zh-FILE-STRUCTURE) · [Deutsch](zh-FILE-STRUCTURE) · [Español](zh-FILE-STRUCTURE) · [فارسی](zh-FILE-STRUCTURE) · [Français](zh-FILE-STRUCTURE) · [हिन्दी](zh-FILE-STRUCTURE) · [Bahasa Indonesia](zh-FILE-STRUCTURE) · [Italiano](zh-FILE-STRUCTURE) · [日本語](zh-FILE-STRUCTURE) · [한국어](zh-FILE-STRUCTURE) · [Nederlands](zh-FILE-STRUCTURE) · [Polski](zh-FILE-STRUCTURE) · [Português](zh-FILE-STRUCTURE) · [Русский](zh-FILE-STRUCTURE) · [Svenska](zh-FILE-STRUCTURE) · [ไทย](zh-FILE-STRUCTURE) · [Türkçe](zh-FILE-STRUCTURE) · [Українська](zh-FILE-STRUCTURE) · [Tiếng Việt](zh-FILE-STRUCTURE) · 中文

---

# 文件结构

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

运行时状态存放在 `/data/adb/vdinstaller/`（配置、日志、暂存区），位于模块目录之外，因此它在更新后保留。

## 从哪里开始

- 要理解引擎，先读 `scripts/common.sh`，再读 `scripts/worker.sh`。
- 要理解界面，读 `webroot/index.html` 和 `webroot/scripts.js`。
- 要自动化它，读 [AI-AGENTS](zh-AI-AGENTS)（`helper.sh` 的 JSON 契约）。
- 要了解各部分如何协同，读 [ARCHITECTURE](zh-ARCHITECTURE)。

## 文档

- [USER-GUIDE](zh-USER-GUIDE), 安装、各种模式、选项、故障排除。
- [ARCHITECTURE](zh-ARCHITECTURE), WebUI、helper 和 worker 如何协同。
- [BINARIES](zh-BINARIES), 捆绑的二进制文件、来源与审计。
- [AI-AGENTS](zh-AI-AGENTS), 无界面的 JSON 契约。

<!-- doc-footer -->

---

> _本文档由 Claude (Anthropic) 生成，并由 VD171 维护。欢迎修正和改进，请参阅 [CONTRIBUTING.md](zh-CONTRIBUTING)。_
