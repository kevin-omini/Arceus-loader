<div align="center">

# Arceus-loader 2.6.4

**Roblox executor untuk Windows 10/11 — HWID lock · Auto-inject · sUNC 98%**

![platform](https://img.shields.io/badge/platform-Windows%2010%2F11-2f81f7?style=flat-square)
![status](https://img.shields.io/badge/status-working-2ea043?style=flat-square)
![build](https://img.shields.io/badge/build-2.6.4-8957e5?style=flat-square)

</div>

## About

Arceus-loader adalah executor ringan dengan injeksi cepat lewat named pipe, dukungan Luau penuh,
dan auto-attach ke `RobloxPlayerBeta.exe` saat game dibuka. Cocok untuk script harian,
tidak perlu injector tambahan.

## Features

- Inject rate ~120 ms, stabil di 20–40 FPS overhead
- UNC/sUNC tinggi, support `hookfunction`, `getrawmetatable`, `firesignal`
- Auto-exec folder (`workspace/autoexec`)
- Script hub bawaan + editor dengan syntax highlight
- Unlock FPS, anti AFK, multi-instance
- Auto-update dengan signature check
- Tanpa key system

## Install

1. Download **Arceus-loader-2.6.4.zip** di [Releases](../../releases/latest)
2. Ekstrak ke folder permanen (jangan di `Downloads`, jangan di `Temp`)
3. Jalankan `Arceus-loader.exe` sebagai Administrator
4. Buka Roblox, tunggu tulisan *Attached*, lalu tekan `Insert` untuk menu

> Sudah termasuk `.NET 6 runtime`. Kalau SmartScreen muncul: **More info → Run anyway**.

## Usage

```lua
-- contoh: ambil semua script hub
loadstring(game:HttpGet("https://raw.githubusercontent.com/kevin-omini/Arceus-loader/main/scripts/hub.lua"))()
```

## Struktur

```
Arceus-loader.exe         main binary
autoexec/          script yang jalan otomatis
scripts/           contoh script
docs/              daftar script & FAQ
```

## FAQ

**Crash saat inject?** Jalankan sebagai admin, matikan overlay (Discord/GeForce), ulang.
**Stuck di Attaching?** Pastikan Roblox versi terbaru dan antivirus tidak memblokir pipe.
**Support mobile?** Tidak, khusus PC.

## Disclaimer

Dipakai untuk keperluan pribadi. Roblox bisa mengubah proteksi kapan saja.
