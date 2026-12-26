# ANGLE MASTER — Serious Game Fotografi

**Kelompok:** BIRI-BIRI  
**Anggota:** Rizky Gusti Afiq Maulana (20230140060)  
**Mata Kuliah:** Serious Game — UCP 2

## Struktur Folder Proyek

```text
angle-master-vscode/
├── index.html             # Aplikasi lengkap (HTML, CSS, dan JavaScript dalam satu berkas sesuai GDD)
├── foto/
│   └── README-FOTO.txt    # Panduan nama file foto asli (4 kartu + 12 soal)
├── .vscode/
│   ├── settings.json      # Pengaturan editor & Live Server (port 5500)
│   └── extensions.json    # Rekomendasi ekstensi VS Code
└── README.md              # Panduan penggunaan proyek
```

## Cara Membuka & Menjalankan di Visual Studio Code

1. Ekstrak file `angle-master-vscode.zip`.
2. Buka **Visual Studio Code**.
3. Pilih **File → Open Folder...** lalu pilih folder `angle-master-vscode`.
4. Install ekstensi **Live Server** (`ritwickdey.LiveServer`) jika belum terpasang (VS Code akan menampilkan rekomendasi otomatis dari `.vscode/extensions.json`).
5. Klik kanan pada `index.html` → pilih **Open with Live Server** (atau klik tombol **Go Live** di pojok kanan bawah VS Code).
6. Game juga tetap bisa dibuka langsung dengan klik ganda `index.html` di browser tanpa server.

## Fitur Utama

- **Player Fotografer Interaktif (SVG):** Kustomisasi nama panggilan, 3 karakter avatar (*Street Pro*, *Studio Creative*, *Visual Storyteller*), 5 warna jaket & strap kamera, tombol uji pose kamera di layar pembuka, serta *live stage* pose dinamis sesuai keempat *angle* selama sesi kuis.
- **Animasi Latar & Efek Kamera:** Grid *rule-of-thirds*, *scanline*, partikel *bokeh*, strip garis bahaya (*hazard stripe*) animasi di tepi kiri, *roll film strip* 12 frame, efek kilat *shutter*, dan SFX sintetis Web Audio API (bisa dinyalakan/dimatikan lewat tombol **SFX: ON/OFF**).
- **Mekanik Penuh Sesuai GDD:** 4 kartu materi, 12 soal (3 per *angle*), opsi A–D acak, penilaian berbasis keyakinan (*Yakin*, *Ragu*, *Menebak*), peringatan baca ulang untuk kasus *Salah + Yakin*, antrean putaran ulang maksimal 2 putaran tambahan, dan **Peta Pemahaman** tanpa skor angka.
- **Dukungan Foto Asli:** Letakkan file gambar sesuai panduan di `foto/README-FOTO.txt`, atau uji cepat lewat tombol **Ganti Foto Asli** langsung di browser.
