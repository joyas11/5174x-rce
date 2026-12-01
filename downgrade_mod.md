# JODU5174x — Downgrade + Modified firmware

**51740** and **51741**, each shipped with a modified `system` image.

This is the complete REL 28_S firmware, so flashing it does two things at once: it **downgrades** the device to the full stock REL 28_S set and applies the **mod** in a single pass.

> ⚠️ **740 and 741 images are NOT interchangeable — flash the file for your exact model.**
> **Flashing the wrong model's firmware overwrites its per-model-signed bootloaders and will permanently brick the device — it drops to EDL with no fastboot and no recovery.** Never cross-flash 740 / 741.

## What the MODIFIED image does

- **Router mode, permanent** — always boots as a LAN router with IPv4 (no Bridge / EoGRE / IP-passthrough), enforced at boot and at runtime.
- **ACS / TR-069 disabled** — no call-home to Jio's ACS server.
- **SSH enabled** — dropbear on the LAN, login `root` / `wikiforce` (TCP 22, LAN side only).

The modified image is the stock system with only those changes. Nothing else is touched — kernel, modem and bootloader remain stock.

## Downloads

Two separate downloads — one per model. Each zip contains the full stock images, `system_mod.bin`, `flash_all_fastboot.bat`, and the checksum files.

- **51740** — [`51740_28_S.MOD.zip`](https://github.com/joyas11/5174x-rce/releases/download/51740_downgrade_mod/51740_28_S.MOD.zip)
- **51741** — [`51741_28_S.MOD.zip`](https://github.com/joyas11/5174x-rce/releases/download/51741_downgrade_mod/51741_28_S.MOD.zip)

Release pages: [51740](https://github.com/joyas11/5174x-rce/releases/tag/51740_downgrade_mod) · [51741](https://github.com/joyas11/5174x-rce/releases/tag/51741_downgrade_mod)

## How to flash

1. Put the ODU into **fastboot** mode and connect it over USB.
2. Run **`flash_all_fastboot.bat`** from your model's folder (Windows).
3. Enter `2` for MODIFIED (or `1` for STOCK), then wait ~2–3 minutes after the reboot.
4. Once it boots, perform a **factory reset** to clear any stale cache from the previous firmware, then let it reboot.

To revert or return to stock, run it again and choose `1` (STOCK).

**After flashing:** `ssh root@<ODU-LAN-IP>` → password `wikiforce`.

## Why it flashes the bootloader / modem / kernel too

This is a full firmware restore, not a system-only patch. Only the `system` partition differs between stock and mod; the script still flashes the matching Rel 28_S kernel, modem and bootloaders so the whole device stays on one consistent Rel 28_S set and both A/B slots remain valid. That's also why the same script doubles as the rollback path. (To switch between stock and mod only, `fastboot flash system <img>` is enough.)

## Files

| File | Description |
|------|-------------|
| `flash_all_fastboot.bat` | Fastboot flasher (stock / modified menu) |
| `system.bin` | Stock system image |
| `system_mod.bin` | Modified system image (Router + ACS off + SSH) |
| `boot.bin`, `qdsp.bin`, `abl.bin`, ... | Kernel, modem, bootloader and other partitions |

## Checksums

| File | MD5 | SHA-256 |
|------|-----|---------|
| `51740_28_S.MOD.zip` | `a6624f83d6680a1fb670bad486663138` | `2a76c0c67889becd2c3cd2af9f283e0ba932ec79b7fd31fc44d19b112d517ac7` |
| `system_mod.bin` (740) | `cedda51081c49f40f7fb6e6f9102b04f` | `036da85c22cb99e9219c04599940d6e8bc14895359fee76002d720136dabd06f` |
| `system.bin` (740) | `4e2ea13e1af05a5643f21108a7bc8c0c` | `7dbd80dfa8c936cad428791d7acd22e773fad7f6a8160254f9d351812f695439` |
| `51741_28_S.MOD.zip` | `3186cbb73c5ea93959bec2706c0e8e2b` | `8db8c4bd2c796977bda05939565f7aafad9908594d35dc16a50e219b40193f5c` |
| `system_mod.bin` (741) | `56cc59f0087707687c9912b2ed760048` | `295765ae0b86df8335eabb62a89b57e88dcbcf903af3a0dbbb975dd361e0a86a` |
| `system.bin` (741) | `7f0efbfb4d14ad26a474f8bc81e1fc31` | `9843ff41e7a57f6bc8307f53a7aa38359d6527af56a8806811b8f05e0ccfce4b` |

Archive hashes are for the zips exactly as built; renaming them does not change the hash. Re-zipping (e.g. to change the internal folder name) will change it — re-hash in that case.

## Credits

- [@skadewitcher-stack](https://github.com/skadewitcher-stack) — for the help.

## Disclaimer

For your own hardware. Modifying or flashing firmware can brick the device — flash at your own risk.

**Make sure you flash the file for your correct model (51740 vs 51741) — cross-flashing will brick the device.**

The full stock image (`system.bin`) is included in the package, so you can re-flash stock (choose `1` STOCK) at any time to roll back.
