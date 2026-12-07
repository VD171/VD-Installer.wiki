**Languages:** [English](BINARIES) | [العربية](ar-BINARIES) | [Čeština](cs-BINARIES) | [Deutsch](de-BINARIES) | [Español](es-BINARIES) | [فارسی](fa-BINARIES) | [Français](fr-BINARIES) | [हिन्दी](hi-BINARIES) | [Bahasa Indonesia](id-BINARIES) | [Italiano](it-BINARIES) | [日本語](ja-BINARIES) | [한국어](ko-BINARIES) | Nederlands | [Polski](pl-BINARIES) | [Português](pt-BINARIES) | [Русский](ru-BINARIES) | [Svenska](sv-BINARIES) | [ไทย](th-BINARIES) | [Türkçe](tr-BINARIES) | [Українська](uk-BINARIES) | [Tiếng Việt](vi-BINARIES) | [中文](zh-BINARIES)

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

> **Languages:** [English](nl-BINARIES) · [العربية](nl-BINARIES) · [Čeština](nl-BINARIES) · [Deutsch](nl-BINARIES) · [Español](nl-BINARIES) · [فارسی](nl-BINARIES) · [Français](nl-BINARIES) · [हिन्दी](nl-BINARIES) · [Bahasa Indonesia](nl-BINARIES) · [Italiano](nl-BINARIES) · [日本語](nl-BINARIES) · [한국어](nl-BINARIES) · Nederlands · [Polski](nl-BINARIES) · [Português](nl-BINARIES) · [Русский](nl-BINARIES) · [Svenska](nl-BINARIES) · [ไทย](nl-BINARIES) · [Türkçe](nl-BINARIES) · [Українська](nl-BINARIES) · [Tiếng Việt](nl-BINARIES) · [中文](nl-BINARIES)

---

# Gebundelde binaries: herkomst en audit

## Principes

- Niets ondoorzichtigs wordt meegeleverd. Elke gebundelde binary wordt op **buildtijd van zijn officiele
  upstream** opgehaald, nooit van een apparaat getrokken, en elk bestand draagt een sha256 zodat de
  payload gereproduceerd kan worden.
- Binaries worden gebundeld voor **alle vier de ABI's** (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`), de
  flash-installer snoeit tot die van het apparaat.
- Ze draaien zelfstandig: de gedeelde-bibliotheek-closure van elke binary wordt ernaast meegeleverd en de
  engine stelt `LD_LIBRARY_PATH` in op de gebundelde `lib/`, dus er is geen afhankelijkheid van een
  geinstalleerde Termux.

## Wat wordt meegeleverd, en vanwaar

| Binary | Van | Waarom |
|---|---|---|
| `jq` (+ `lib/`) | de Termux-pakketrepository (`packages.termux.dev/apt`), officiele `.deb` | de engine spreekt JSON, `jq` parseert argumenten en bouwt antwoorden. |
| `abx2xml` / `xml2abx` | [rhythmcache/android-xml-converter](https://github.com/rhythmcache/android-xml-converter) release | decodeer/codeer Android binaire XML (ABX) voor de `packages.xml`-installatiebron-spoof, waar het apparaat `/system/bin/abx2xml` mist (pre-A12). De eigen converter van het apparaat heeft de voorkeur indien aanwezig. |
| `vdlu/verify/<abi>/ed25519-mini` | de canonieke [VDLiveUpdate](https://github.com/VD171/VDLiveUpdate)-engine | verifieer de ed25519-handtekening op flashless (VDLU) updates, zonder OpenSSL. |

De buildstap is `.github/scripts/build_bin.sh`: hij lost het Termux-pakket plus zijn transitieve
afhankelijkheden op, pakt de `.deb`'s uit, kopieert de gewenste binaries en de gedeelde-bibliotheek-
closure die elk nodig heeft (opgelost met `readelf`), en haalt dan de zelfstandige ABX-converter op.

## Het manifest op het apparaat: `PROVENANCE.json`

Elke `bin/<abi>/` draagt een `PROVENANCE.json` die elk meegeleverd bestand opsomt (pad, grootte, sha256)
en de upstream-bron van elk (pakket, versie, URL, archief-sha256). Het overleeft het snoeien van de ABI
op het apparaat, dus het audittraject wordt met de module zelf meegeleverd.

## Hoe te verifieren

1. Open `bin/<abi>/PROVENANCE.json` op het apparaat of in de flashbare zip.
2. Haal elke vastgepinde bron opnieuw op van de URL die het registreert.
3. Pak uit en vergelijk de sha256 van elk bestand met het manifest.

De flashbare zip draagt daarnaast een `.sha256`-metgezel naast elk meegeleverd bestand, `customize.sh`
verifieert ze bij het flashen en **breekt af** bij elke mismatch (een beschadigde of afgekapte zip).

## Melden

Een mismatch of een herkomstbezwaar gevonden? Meld het privaat, zie [SECURITY.md](nl-SECURITY).

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VD171. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
