<div align="center">

<img src="assets/icon.png" alt="LeonidaID Radio Icon" width="180" />

# LeonidaID Radio

**Live Indonesian Internet Radio Streaming (`HTTP` & `HTTPS` MP3) for Grand Theft Auto VI on PS5**

[![Version](https://img.shields.io/badge/Version-v0.1.0--alpha-ff4b91?style=for-the-badge)](https://github.com/heryandp/leonida-id-radio-public/releases)
[![Platform](https://img.shields.io/badge/Platform-PS5-0070d1?style=for-the-badge&logo=playstation)](https://github.com/heryandp/leonida-id-radio-public)
[![Title ID](https://img.shields.io/badge/Title%20ID-PPSA38500-7c3aed?style=for-the-badge)](https://github.com/heryandp/leonida-id-radio-public)
[![Author](https://img.shields.io/badge/Author-hax0rnesia-1f2937?style=for-the-badge)](https://github.com/heryandp/leonida-id-radio-public)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)
[![Support on Saweria](https://img.shields.io/badge/Support%20on-Saweria-fa8231?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://saweria.co/heryandp)

</div>

---

## About

**LeonidaID Radio** (`LeonidaIDRadio.elf`) is a standalone PS5 payload that streams **live Indonesian internet radio** directly into **GTA VI's in-game Radio Wheel** — without modifying any game files on disk.

Tune into your vehicle radio in Leonida and listen to 52 curated Indonesian stations (`Hardrock FM`, `I-Radio`, `Trax FM`, `Prambors`, `Elshinta`, `RRI Pro 1`, `Global Radio`, `V Radio`, `RDI`, `Suara Giri`, `Dahlia FM`, `Imelda FM`, and more), control playback from a **Mini Web UI** on your phone/PC (`http://<PS5-IP>:9095`), or switch stations directly with your controller.

Looking for Indonesian / regional language subtitles for GTA VI? Check out the companion project: **[LeonidaID](https://github.com/heryandp/leonida-id-public)**.

> **Early Alpha (`v0.1.0-alpha`):** Live audio streaming into GTA VI's in-game Radio Wheel (`Hardrock 87.6 FM Jakarta`), PS5 notifications, and the Mini Web UI have been **verified working on real PS5 hardware**. Compatibility and stability polish are ongoing — feedback and bug reports are welcome.

---

## Highlights

| Feature | Details |
| :--- | :--- |
| **Game & Version** | Grand Theft Auto VI (`EP1004-PPSA38500_00`, v`01.002.001`) |
| **Stations Included** | **52 Indonesian MP3 radio stations** (`HTTP` & `HTTPS` TLS 1.2) |
| **Local / USB Audio** | Scans `/data/GTA6-ID/music`, `/data/GTA6-ID/radio`, `/mnt/usb0..7/{music,radio}` for `.mp3`, `.wav`, `.flac`, `.ogg` (auto-advance) |
| **Custom Stations** | Add/remove `http://` or `https://` MP3 streams via Web UI or `/data/GTA6-ID/radio.txt` |
| **Custom Wheel Icon** | Unlocks the wheel slot with a custom **128x128 RGBA Radio Wheel icon** |
| **Mini Web UI** | Mobile-friendly control panel at `http://<PS5-IP>:9095` (`Radio Online \| Musik Lokal`, search, **Rescan Musik**, play/pause, volume, add URL) |
| **On-Screen Popups** | Native PS5 notifications show Web UI IP on launch and active station/track changes |
| **Compatibility** | Compatible with `LeonidaID`, `LeonidaLoader`, `LPZ-Framegen`, `ps-patch-system`, and `nanoDNS` |
| **Author** | `hax0rnesia` |

---

## Demo & Proof (Real PS5 Hardware)

<table>
  <tr>
    <td align="center" width="50%">
      <strong>In-Game Radio Streaming Demo (PS5 Gameplay, 1m Clip)</strong><br />
      <a href="https://github.com/heryandp/leonida-id-radio-public/releases/download/v0.1.0-alpha/demo_radio.mp4">
        <img src="assets/demo_thumb.jpg" alt="LeonidaID Radio PS5 In-Game Demo" />
      </a><br />
      <a href="https://github.com/heryandp/leonida-id-radio-public/releases/download/v0.1.0-alpha/demo_radio.mp4">Download / Watch <code>demo_radio.mp4</code></a> · <a href="assets/demo_radio.mp4">Repo Video File</a>
    </td>
    <td align="center" width="50%">
      <strong>Mini Web UI (<code>http://&lt;PS5-IP&gt;:9095</code>)</strong><br />
      <a href="assets/webui_screenshot.png">
        <img src="assets/webui_screenshot.png" alt="LeonidaID Radio Web UI Screenshot" />
      </a><br />
      <em>Live streaming Hardrock 87.6 FM Jakarta (52 Indonesian stations ready)</em>
    </td>
  </tr>
</table>

---

## Download

| Release | File | Size | SHA256 |
| :--- | :--- | :--- | :--- |
| **[v0.1.0-alpha (Pre-release)](https://github.com/heryandp/leonida-id-radio-public/releases/tag/v0.1.0-alpha)** | [`LeonidaIDRadio.elf`](https://github.com/heryandp/leonida-id-radio-public/releases/download/v0.1.0-alpha/LeonidaIDRadio.elf) | `934 KB` | `8c738d469e19c9f940ce7b50264c877610837c27da4ea363ee476a085f66802c` |

---

## How to Install & Use

1. Download **`LeonidaIDRadio.elf`** from [Releases](https://github.com/heryandp/leonida-id-radio-public/releases).
2. Make sure your PS5 has internet routing for radio streams (or copy `.mp3`, `.wav`, `.flac`, or `.ogg` files into `/data/GTA6-ID/music`, `/data/GTA6-ID/radio`, or `usb:/music`, `usb:/radio`). If you use **`nanoDNS`** or a WebKit/blocker DNS (such as `45.56.67.85`), external radio domains automatically fall back to direct UDP DNS resolution (`1.1.1.1` / `8.8.8.8`) without modifying your PS5 DNS settings.
3. Send `LeonidaIDRadio.elf` to your PS5 using any ELF loader (port `9021`) before or during GTA VI.
4. Wait for the PS5 popup notification showing your Mini Web UI address:
   ```text
   LeonidaID Radio aktif! UI: http://<PS5-IP>:9095
   ```
5. In GTA VI, enter a vehicle, open the **Radio Wheel**, and select the custom station slot (showing the **LeonidaID Radio** icon).
6. Switch between **Radio Online** and **Local / USB Audio** anytime:
   - **PS5 Controller (while custom radio is tuned in):** **`L3 + D-Pad Up`** toggles **Radio <-> Musik Lokal** mode cleanly (remembering your last station/track in each mode); **`L3 + D-Pad Left`** / **`L3 + D-Pad Right`** steps within the active list.
   - **Phone or PC Browser:** open **`http://<PS5-IP>:9095`**, switch between **`Radio Online`** and **`Musik Lokal`** tabs (tap **Rescan Musik** after plugging a USB drive), search, or select any item directly. Local track playback auto-advances to the next track when finished.

---

## Custom Playlist (`/data/GTA6-ID/radio.txt`)

On first run, `/data/GTA6-ID/radio.txt` is created with all 52 verified Indonesian stations in `Name|URL` format:

```text
Hardrock 87.6 FM Jakarta|http://stream.radiojar.com/7csmg90fuqruv
I-Radio Jakarta|http://stream.radiojar.com/4ywdgup3bnzuv
Prambors Semarang|https://stream.tujuhcahaya.com/radio/8020/radio.mp3
```

You can edit `/data/GTA6-ID/radio.txt` over FTP or add/delete stations directly through the Mini Web UI (`http://<PS5-IP>:9095`). Diagnostic logs are written to `/data/GTA6-ID/radio.log`.

---

## Known Limits & Compatibility

- **Format Support:** Supports **`.mp3`**, **`.wav`**, **`.flac`**, and **`.ogg` (Vorbis)** files (local/USB via `dr_mp3`, `dr_wav`, `dr_flac`, and `stb_vorbis`) and **MP3** streams over **`http://`** and **`https://`** (TLS 1.2 max; TLS-1.3-only servers or AAC/HLS `.m3u8` streams are not supported yet).
- **Custom Radio Wheel Icon & Save-Load Crash Fix (`#135`):** Creates a `128x128` RGBA UI texture via a brief one-shot hook at `0x1F6B340` (`0x8F69000..0x8F691CF`) and assigns it to donor row `0x914C61B6` while unpaused (restoring the game's original texture while paused / on slot drop every 50 ms so loading a save never triggers a streaming allocator `SIGBUS` crash). Active station/track names still appear in PS5 notifications and the Mini Web UI.
- **Long-Session & Mod Menu Stability:** Fixes 5–30 minute idle crashes and **`LeonidaLoader`** conflicts by replacing `kernel_mprotect` RWX mutations with `phys_rw` CR3+dmap writes (FW `1.00–13.60`), gating streaming/ring writes to active station playback, moving `HttpStream`/`drmp3` buffers off the thread stack, batching 2048-frame PCM writes, and re-detecting rebuilt radio objects.
- **`ps-patch-system` & Mod Coexistence:** Waits 3 seconds after `eboot.bin` detection (`RVA_RADIO_OBJ != 0`) to clear `ps-patch-system`'s startup `SIGSTOP`/XML patching window and skips `GetText` (`0x2914920`) signature checks. Compatible alongside **`LeonidaID v0.2.x`** (`49661` vs `49662` lock ports), **`LPZ-Framegen`**, **`LeonidaLoader`**, and **`ps-patch-system`**. Do not enable **VI-Patch Custom Radio (`inject` mode)** simultaneously (`0xA395598` / `0x8F6B9A0` wave-player slot).
- **Safe-Memory Conflict Protection:** Checks wave-player vtable, `.bss` state, and `.text` cave before patching and via ~2s runtime watchdog. If another mod conflicts or overwrites the cave, **LeonidaID Radio** restores hooks (`0xA395598` / `0x1F6B340`), cleanly stops Web UI/streamer threads with zero leak, displays a PS5 debug popup (`Cek /data/GTA6-ID/radio.log`), and exits only the `.elf` without crashing the game.
- **Direct DNS Fallback (`1.1.1.1` / `8.8.8.8`):** If the console's configured DNS (e.g. WebKit host DNS `45.56.67.85`) fails or sinkholes external hosts, radio domains resolve automatically via `1.1.1.1` → `8.8.8.8` while keeping Sony domains blocked on your PS5 DNS.
- **Upgrade Note:** If upgrading from an older local/test `radio.txt`, delete the old `radio.txt` file once so the 52-station default list regenerates. Local/USB audio files (`[MP3]`, `[WAV]`, `[FLAC]`, `[OGG]`) are scanned dynamically at startup and on **Rescan Musik** without cluttering `radio.txt`.

---

## Support the Project

Enjoying LeonidaID Radio? Support the project on **Saweria** to help keep updates free for everyone:

<div align="center">

[![Support via Saweria](https://img.shields.io/badge/Donate%20via%20Saweria-saweria.co%2Fheryandp-fa8231?style=for-the-badge&logo=ko-fi&logoColor=white)](https://saweria.co/heryandp)

**[https://saweria.co/heryandp](https://saweria.co/heryandp)**

</div>

---

## Disclaimer & License

- Unofficial fan-made mod. No copyrighted game files are included or distributed here.
- Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 **hax0rnesia**.
