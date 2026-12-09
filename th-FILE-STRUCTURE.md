**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | ไทย | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](th-FILE-STRUCTURE) · [العربية](th-FILE-STRUCTURE) · [Čeština](th-FILE-STRUCTURE) · [Deutsch](th-FILE-STRUCTURE) · [Español](th-FILE-STRUCTURE) · [فارسی](th-FILE-STRUCTURE) · [Français](th-FILE-STRUCTURE) · [हिन्दी](th-FILE-STRUCTURE) · [Bahasa Indonesia](th-FILE-STRUCTURE) · [Italiano](th-FILE-STRUCTURE) · [日本語](th-FILE-STRUCTURE) · [한국어](th-FILE-STRUCTURE) · [Nederlands](th-FILE-STRUCTURE) · [Polski](th-FILE-STRUCTURE) · [Português](th-FILE-STRUCTURE) · [Русский](th-FILE-STRUCTURE) · [Svenska](th-FILE-STRUCTURE) · ไทย · [Türkçe](th-FILE-STRUCTURE) · [Українська](th-FILE-STRUCTURE) · [Tiếng Việt](th-FILE-STRUCTURE) · [中文](th-FILE-STRUCTURE)

---

# โครงสร้างไฟล์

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

สถานะขณะรันอยู่ที่ `/data/adb/vdinstaller/` (config, logs, staging) นอกไดเรกทอรีของโมดูล จึงอยู่รอดข้าม
การอัปเดต

## เริ่มต้นจากตรงไหน

- เพื่อเข้าใจเอนจิน ให้อ่าน `scripts/common.sh` แล้วตามด้วย `scripts/worker.sh`
- เพื่อเข้าใจ UI ให้อ่าน `webroot/index.html` และ `webroot/scripts.js`
- เพื่อทำให้อัตโนมัติ ให้อ่าน [AI-AGENTS](th-AI-AGENTS) (สัญญา JSON ของ `helper.sh`)
- เพื่อดูว่ามันประกอบกันอย่างไร ให้อ่าน [ARCHITECTURE](th-ARCHITECTURE)

## เอกสาร

- [USER-GUIDE](th-USER-GUIDE), การติดตั้ง โหมดต่าง ๆ ตัวเลือก การแก้ปัญหา
- [ARCHITECTURE](th-ARCHITECTURE), WebUI, helper และ worker ประกอบกันอย่างไร
- [BINARIES](th-BINARIES), ไบนารีที่มาพร้อม ที่มา และการตรวจสอบ
- [AI-AGENTS](th-AI-AGENTS), สัญญา JSON แบบไม่มีส่วนติดต่อ

<!-- doc-footer -->

---

> _เอกสารนี้สร้างขึ้นด้วย Claude (Anthropic) และดูแลโดย VD171 ยินดีรับการแก้ไขและการปรับปรุง ดู [CONTRIBUTING.md](th-CONTRIBUTING)_
