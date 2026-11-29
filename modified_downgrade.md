# JODU5174x — Downgrade + Modified firmware

**51740** and **51741**, each with a modified
`system` image.

> ⚠️ **740 and 741 images are NOT interchangeable — flash the file for your exact model.**

## What the MODIFIED image does

- **Router mode, permanent** — always boots as a LAN router with IPv4 (no Bridge / EoGRE / IP-passthrough), enforced at boot and at runtime.
- **ACS / TR-069 disabled** — no call-home to Jio's ACS server.
- **SSH** — dropbear on the LAN, login `root` / `wikiforce` (TCP 22, LAN side only).

Nothing else is changed: kernel, modem, bootloader and the eSIM/pSIM are untouched.

## Downloads

Two separate downloads — one per model. Each contains the stock images, `system_mod.bin`, and its own
`flash_all_fastboot.bat`.

- **51740** — https://gofile.io/d/qXmFXZ9y
- **51741** — https://gofile.io/d/aYb4PgGw

## How to flash

1. Put the ODU in **fastboot** mode and connect USB.
2. Run **`flash_all_fastboot.bat`** from your model's folder (Windows).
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
| `boot.bin`, `qdsp.bin`, `abl.bin`, ... | Kernel, modem, bootloader, other partitions |

**Modified `system_mod.bin`:**

| Model | Size | SHA-256 |
|-------|------|---------|
| 741 | 77,070,336 B | `3f7df795716f0408007f8461c81a242988910e782941961706b0b9507f5892f8` |
| 740 | 86,769,664 B | `036da85c22cb99e9219c04599940d6e8bc14895359fee76002d720136dabd06f` |

## Credits

- [@skadewitcher-stack](https://github.com/skadewitcher-stack) — for the help.

## Disclaimer

For your own hardware. Modifying / flashing firmware can brick the device — flash at your own risk.
The modified image keeps the stock image intact so you can roll back.
