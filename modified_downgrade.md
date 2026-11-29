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

Two separate downloads — one per model. Each contains the full stock images, `system_mod.bin`,
`flash_all_fastboot.bat` and `CHECKSUMS.md5`.

- **51740** — https://github.com/joyas11/5174x-rce/releases/tag/51740_downgrade+modified
- **51741** — https://github.com/joyas11/5174x-rce/releases/tag/51741_downgrade+modified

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
| `CHECKSUMS.md5` | MD5 of every `.bin` |

## Checksums
