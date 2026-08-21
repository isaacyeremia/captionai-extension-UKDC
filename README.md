# CaptionAI Extension

Ekstensi Chrome (Manifest V3) yang menampilkan *closed caption* real-time Bahasa Indonesia di atas video/audio pada tab aktif, dengan menangkap audio tab dan mengirimkannya ke [CaptionAI Server](https://github.com/isaacyeremia/captionai-server-UKDC) lewat WebSocket.

Proyek ini merupakan bagian dari Tugas Akhir (skripsi) di **Universitas Katolik Darma Cendika (UKDC)**.

> Catatan: proyek ini murni ekstensi browser (tidak ada proses server di dalamnya), sehingga tidak memerlukan Docker. Backend-nya ada di repo [captionai-server-UKDC](https://github.com/isaacyeremia/captionai-server-UKDC).

## Struktur

- `manifest.json` — konfigurasi ekstensi (MV3)
- `background.js` — service worker, mengatur start/stop caption & status
- `content.js` — di-inject ke halaman, menangkap audio & menampilkan caption overlay
- `popup.html` / `popup.js` — UI popup toolbar
- `icons/` — ikon ekstensi

## Cara Install (Developer Mode)

1. Buka `chrome://extensions` di Chrome.
2. Aktifkan **Developer mode** (pojok kanan atas).
3. Klik **Load unpacked**, lalu pilih folder repo ini.
4. Buka video/audio di tab mana pun, klik ikon CaptionAI di toolbar, lalu **Start**.

## Konfigurasi Server

Ekstensi terhubung ke backend WebSocket yang alamatnya diizinkan lewat `host_permissions` di `manifest.json`:

```json
"host_permissions": [
  "http://localhost:8000/*",
  "ws://localhost:8000/*",
  "https://isaacyn-captionai-server-v2.hf.space/*",
  "wss://isaacyn-captionai-server-v2.hf.space/*"
]
```

Untuk memakai server sendiri (misal hasil deploy dari `captionai-server-UKDC`), tambahkan/ubah host di atas sesuai alamat server, lalu reload ekstensi.

## Permissions

| Permission    | Alasan                                              |
|---------------|------------------------------------------------------|
| `activeTab`   | Akses ke tab yang sedang aktif untuk overlay caption |
| `scripting`   | Inject `content.js` secara dinamis                   |
