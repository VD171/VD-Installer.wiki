**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | فارسی | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](fa-FILE-STRUCTURE) · [العربية](fa-FILE-STRUCTURE) · [Čeština](fa-FILE-STRUCTURE) · [Deutsch](fa-FILE-STRUCTURE) · [Español](fa-FILE-STRUCTURE) · فارسی · [Français](fa-FILE-STRUCTURE) · [हिन्दी](fa-FILE-STRUCTURE) · [Bahasa Indonesia](fa-FILE-STRUCTURE) · [Italiano](fa-FILE-STRUCTURE) · [日本語](fa-FILE-STRUCTURE) · [한국어](fa-FILE-STRUCTURE) · [Nederlands](fa-FILE-STRUCTURE) · [Polski](fa-FILE-STRUCTURE) · [Português](fa-FILE-STRUCTURE) · [Русский](fa-FILE-STRUCTURE) · [Svenska](fa-FILE-STRUCTURE) · [ไทย](fa-FILE-STRUCTURE) · [Türkçe](fa-FILE-STRUCTURE) · [Українська](fa-FILE-STRUCTURE) · [Tiếng Việt](fa-FILE-STRUCTURE) · [中文](fa-FILE-STRUCTURE)

---

# ساختار فایل‌ها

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

وضعیت زمان اجرا در `/data/adb/vdinstaller/` قرار دارد (config، logها، staging)، خارج از پوشه‌ی ماژول، پس
از به‌روزرسانی‌ها دوام می‌آورد.

## از کجا شروع کنیم

- برای درک موتور، `scripts/common.sh` و سپس `scripts/worker.sh` را بخوانید.
- برای درک رابط کاربری، `webroot/index.html` و `webroot/scripts.js` را بخوانید.
- برای خودکارسازی آن، [AI-AGENTS](fa-AI-AGENTS) (قرارداد JSON مربوط به `helper.sh`) را بخوانید.
- برای اینکه ببینید چگونه کنار هم قرار می‌گیرند، [ARCHITECTURE](fa-ARCHITECTURE) را بخوانید.

## مستندات

- [USER-GUIDE](fa-USER-GUIDE), نصب، حالت‌ها، گزینه‌ها، عیب‌یابی.
- [ARCHITECTURE](fa-ARCHITECTURE), چگونگی کنار هم قرار گرفتن WebUI، helper و worker.
- [BINARIES](fa-BINARIES), باینری‌های همراه، منشأ و حسابرسی.
- [AI-AGENTS](fa-AI-AGENTS), قرارداد JSON بدون رابط.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
