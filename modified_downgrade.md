# JODU5174x — Downgrade + Modified firmware

Firmware for the **JODU51740** and **JODU51741**, with a modified
`system` image that unlocks the device.

> ⚠️ **740 and 741 images are NOT interchangeable — flash the file for your exact model.**

## What the MODIFIED image does

- **Router mode, permanent** — always boots as a LAN router with IPv4 (no Bridge / EoGRE / IP-passthrough), enforced at boot and at runtime.
- **ACS / TR-069 disabled** — no call-home to Jio's ACS server.
- **SSH** — dropbear on the LAN, login `root` / `wikiforce` (TCP 22, LAN side only).

Nothing else is changed: kernel, modem, bootloader are untouched.

## Downloads

- **JODU51741** — https://gofile.io/d/14328204-eb18-4d96-9383-e4d8ad2020f5
- **JODU51740** — uploading…

## How to flash

1. Put the ODU in **fastboot** mode and connect USB.
2. Run **`flash_all_fastboot.bat`** (Windows).
3. Type `2` for MODIFIED (or `1` for STOCK), then wait ~2–3 minutes after reboot.

To revert, run it again and choose `1` (STOCK).

**After flashing:** `ssh root@<ODU-LAN-IP>` → password `wikiforce`.

> Flashing only the `system` partition is enough to switch between stock and mod. The script is a full
> restore and re-flashes everything; it uses whichever system image you pick.

## Files

| File | Description |
|------|-------------|
| `flash_all_fastboot.bat` | Fastboot flasher (stock / modified menu) |
| `system.bin` | Stock system image |
| `system_mod.bin` | Modified system image (Router + ACS off + SSH) |
| `boot.bin`, `qdsp.bin`, `abl.bin`, … | Kernel, modem, bootloader, other partitions |

**741 `system_mod.bin`** — 77,070,336 B — `sha256: 3f7df795716f0408007f8461c81a242988910e782941961706b0b9507f5892f8`

## Disclaimer

For your own hardware. Modifying / flashing firmware can brick the device — flash at your own risk.
The modified image keeps the stock image intact so you can roll back.
