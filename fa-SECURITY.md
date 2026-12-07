**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | فارسی | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](fa-SECURITY) · [العربية](fa-SECURITY) · [Čeština](fa-SECURITY) · [Deutsch](fa-SECURITY) · [Español](fa-SECURITY) · فارسی · [Français](fa-SECURITY) · [हिन्दी](fa-SECURITY) · [Bahasa Indonesia](fa-SECURITY) · [Italiano](fa-SECURITY) · [日本語](fa-SECURITY) · [한국어](fa-SECURITY) · [Nederlands](fa-SECURITY) · [Polski](fa-SECURITY) · [Português](fa-SECURITY) · [Русский](fa-SECURITY) · [Svenska](fa-SECURITY) · [ไทย](fa-SECURITY) · [Türkçe](fa-SECURITY) · [Українська](fa-SECURITY) · [Tiếng Việt](fa-SECURITY) · [中文](fa-SECURITY)

---

# سیاست امنیتی

## مدل تهدید در یک خط

VDInstaller با دسترسی root اجرا می‌شود و APKهایی را نصب می‌کند که کاربر به‌صراحت انتخاب می‌کند؛ خاموش کردن
وریفایر Play Protect برای یک نصب، یک اسکن بدافزار را غیرفعال می‌کند، پس این «نصب بدون اصطکاک» است، نه «نصب
امن», فقط APKهایی را نصب کنید که به آن‌ها اعتماد دارید.

## کاری که می‌کند و کاری که نمی‌کند

- به‌طور پیش‌فرض وریفایر بسته را به وضعیت دقیق پیشین خود بازمی‌گرداند (باقی گذاشتن یک `0`/`1` در جایی که هیچ
  مقداری نبوده، خودش یک نشانه است، پس دوباره حذف می‌شود).
- هرگز به پیکربندی HMA-OSS شما دست نمی‌زند؛ مخفی کردن اپ‌ها توصیه‌ای است که خودتان انجام می‌دهید.
- ویرایش منبع نصب در `packages.xml` از ABX آگاه است، پیش از هر تغییر از فایل زنده یک نسخه‌ی پشتیبان بایت‌به‌بایت
  می‌گیرد، برای اعتبارسنجی یک رفت‌وبرگشت انجام می‌دهد و در صورت هرگونه خطا فایل زنده را دست‌نخورده باقی می‌گذارد.
- باینری‌های همراه در زمان بیلد از upstream رسمی‌شان دریافت می‌شوند و یک `PROVENANCE.json` به همراه دارند.

## گزارش یک آسیب‌پذیری

لطفاً ابتدا به‌صورت خصوصی گزارش دهید. مراحل بازتولید، نسخه‌ی متاثر و تاثیر را شامل کنید.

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

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
