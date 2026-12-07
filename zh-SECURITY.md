**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | 中文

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

> **Languages:** [English](zh-SECURITY) · [العربية](zh-SECURITY) · [Čeština](zh-SECURITY) · [Deutsch](zh-SECURITY) · [Español](zh-SECURITY) · [فارسی](zh-SECURITY) · [Français](zh-SECURITY) · [हिन्दी](zh-SECURITY) · [Bahasa Indonesia](zh-SECURITY) · [Italiano](zh-SECURITY) · [日本語](zh-SECURITY) · [한국어](zh-SECURITY) · [Nederlands](zh-SECURITY) · [Polski](zh-SECURITY) · [Português](zh-SECURITY) · [Русский](zh-SECURITY) · [Svenska](zh-SECURITY) · [ไทย](zh-SECURITY) · [Türkçe](zh-SECURITY) · [Українська](zh-SECURITY) · [Tiếng Việt](zh-SECURITY) · 中文

---

# 安全策略

## 一句话威胁模型

VDInstaller 以 root 运行，并安装用户明确选择的 APK，为某次安装关闭 Play Protect 验证器会禁用恶意软件扫描，
所以这是“无摩擦安装”，而非“安全安装”, 只安装你信任的 APK。

## 它做什么与不做什么

- 默认情况下，它会将软件包验证器恢复到其之前的确切状态（在原本什么都没有的地方留下一个 `0`/`1` 本身
  就是一个痕迹，因此会再次将其删除）。
- 它绝不触碰你的 HMA-OSS 设置，隐藏应用是一项由你自己执行的建议。
- `packages.xml` 的安装来源编辑是 ABX 感知的，会在任何更改之前对活动文件进行逐字节精确备份，进行往返
  校验，并在任何失败时保持活动文件不被改动。
- 捆绑的二进制文件在构建时从其官方上游获取，并附带一个 `PROVENANCE.json`。

## 报告漏洞

请先私下报告。请包含重现步骤、受影响的版本以及影响。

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

> _本文档由 Claude (Anthropic) 生成，并由 VD171 维护。欢迎修正和改进，请参阅 [CONTRIBUTING.md](zh-CONTRIBUTING)。_
