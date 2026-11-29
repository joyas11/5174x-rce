# JODU5174x — Downgrade + Modified firmware

**51740** and **51741**, each with a modified `system` image.

Full Rel 28_S firmware, so this is both a **downgrade** (flashes the complete stock Rel 28_S set)
and a **mod**.

> ⚠️ **740 and 741 images are NOT interchangeable — flash the file for your exact model.**

## What the MODIFIED image does

- **Router mode, permanent** — always boots as a LAN router with IPv4 (no Bridge / EoGRE / IP-passthrough), enforced at boot and at runtime.
- **ACS / TR-069 disabled** — no call-home to Jio's ACS server.
- **SSH** — dropbear on the LAN, login `root` / `wikiforce` (TCP 22, LAN side only).

The modified image is the stock system with just those changes — nothing else is altered; kernel,
modem and bootloader stay stock.

## Downloads

Two separate downloads — one per model. Each zip contains the full stock images, `system_mod.bin`,
`flash_all_fastboot.bat` and the checksum files.

- **51740** — [download](https://github.com/joyas11/5174x-rce/releases/download/51740_downgrade%2Bunlocked/51740.28_S.flash.zip)
- **51741** — [download](https://github.com/joyas11/5174x-rce/releases/download/51741_downgrade%2Bunlocked/51741_28_S.flash.zip)

Release pages: [51740](https://github.com/joyas11/5174x-rce/releases/tag/51740_downgrade%2Bunlocked) · [51741](https://github.com/joyas11/5174x-rce/releases/tag/51741_downgrade%2Bunlocked)

## How to flash

1. Put the ODU in **fastboot** mode and connect USB.
2. Run **`flash_all_fastboot.bat`** from your model's folder (Windows).
3. Type `2` for MODIFIED (or `1` for STOCK), then wait ~2–3 minutes after reboot.

To revert / re-flash stock, run it again and choose `1` (STOCK).

**After flashing:** `ssh root@<ODU-LAN-IP>` → password `wikiforce`.

## Why it flashes bootloader / modem / kernel too

It's a full firmware restore, not a system-only patch. Only the `system` partition changes
(stock <-> mod), but the kernel and modem must match it to work correctly, so they're flashed too.
Everything else is re-flashed stock to keep the whole device on one consistent Rel 28_S set and to
keep both A/B slots valid. That's why the same script is also the rollback path. (To switch
stock <-> mod only, `fastboot flash system <img>` is enough.)

## Files

| File | Description |
|------|-------------|
| `flash_all_fastboot.bat` | Fastboot flasher (stock / modified menu) |
| `system.bin` | Stock system image |
| `system_mod.bin` | Modified system image (Router + ACS off + SSH) |
| `boot.bin`, `qdsp.bin`, `abl.bin`, ... | Kernel, modem, bootloader, other partitions |

## Checksums
MD5: 51740.28_S.flash.zip 8e1eb1dd00a3f0db03266b5387e0172b system_mod.bin (740) cedda51081c49f40f7fb6e6f9102b04f system.bin (740) 4e2ea13e1af05a5643f21108a7bc8c0c 51741_28_S.flash.zip c82f39d530b44e597943647129dd1bc5 system_mod.bin (741) dddba3571d14982c9bf452e1da410c1a system.bin (741) 7f0efbfb4d14ad26a474f8bc81e1fc31

SHA-256: 51740.28_S.flash.zip d90b2e01b62d8062ee387e62511de097fc55e58d1fddf7d53930ef74cad2156a system_mod.bin (740) 036da85c22cb99e9219c04599940d6e8bc14895359fee76002d720136dabd06f 51741_28_S.flash.zip 7f6ae0daa60dcaaf90021f18edab6bf5528b5e3c4336c8548c3d19af3f764ff7 system_mod.bin (741) 3f7df795716f0408007f8461c81a242988910e782941961706b0b9507f5892f8

## Credits

- [@skadewitcher-stack](https://github.com/skadewitcher-stack) — for the help.

## Disclaimer

For your own hardware. Modifying / flashing firmware can brick the device — flash at your own risk.
The modified image keeps the stock image intact so you can roll back.
