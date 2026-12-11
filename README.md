# ☠ Dangerous Client — Fabric 1.21.11

## Build
1. Install **JDK 21**.
2. Buka folder ini di IntelliJ IDEA (Open → pilih folder), tunggu Gradle selesai sync.
   Atau lewat terminal: `./gradlew build` (Windows: `gradlew.bat build`).
3. Hasil: `build/libs/dangerous-client-1.0.0.jar` → taruh di `.minecraft/mods` bersama **Fabric API**.
4. Tes cepat tanpa install: `./gradlew runClient`.

## Kontrol
- **Right Shift** = buka Click GUI
- Klik kiri: toggle • Klik kanan: buka setting • Klik tengah: ganti keybind (DEL = hapus)
- Seret header panel & elemen HUD saat GUI terbuka. Ketik untuk mencari modul. Scroll untuk geser panel.
- Config tersimpan otomatis di `config/dangerous-client.json`.

## Modul
| Kategori | Modul |
|---|---|
| Combat | Auto Totem, Pop Counter |
| Render | Storage ESP, Player ESP, Item ESP, Logout Spots, Fullbright, Freecam, Free Look |
| World | Sus Chunks, Base Finder |
| Misc | Visual Range, Death Waypoints, Spotify |
| Client | Click GUI, HUD (6 tema), Notifications |

HUD: Watermark, Module List animasi, Info (FPS/Ping/TPS/Speed/Server), Coordinates (+ konversi Nether), Armor, Nearby Players, widget Spotify, notifikasi pop-up. Streamer Mode menyembunyikan koordinat & IP.

## Spotify
- **Windows**: judul & artis dari jendela Spotify, kontrol lewat tombol media. Posisi lagu diestimasi, jadi lirik sinkron mulai dari lagu berikutnya setelah game dibuka, dan bisa meleset kalau lagu di-seek manual.
- **macOS**: lewat AppleScript, posisi akurat.
- **Linux**: butuh `playerctl` (`sudo apt install playerctl`).
- Lirik dari lrclib.net. Tombol ◀◀ ▶ ▶▶ muncul di widget saat GUI terbuka; bisa juga diberi keybind di setting modul Spotify.

## Catatan
- ESP digambar dengan memproyeksikan posisi dunia ke layar, jadi selalu tembus tembok.
- Sus Chunks & Base Finder hanya melihat chunk yang dikirim server ke kamu.
