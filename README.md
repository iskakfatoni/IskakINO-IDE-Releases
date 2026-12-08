# IskakINO-IDE

**IskakINO-IDE** adalah aplikasi IDE desktop native untuk **Windows (x64)** yang ringan, cepat, dan dirancang khusus untuk bekerja **100% secara offline** dalam pemrograman mikrokontroler **Arduino AVR**, **ESP8266**, **ESP32**, serta **Python / MicroPython** — dengan antarmuka berbahasa Indonesia yang modern dan bersih.

---

## Kegunaan Utama
- **Praktikum Sekolah, Kampus, & Workshop Tanpa Internet**: Instalasi sekali jalan untuk laboratorium komputer atau ruang kelas — seluruh kompiler, core board, pustaka standar, hingga driver USB sudah tersedia secara offline.
- **Pengembangan IoT C++ & MicroPython dalam Satu IDE**: Tulis dan unggah sketch Arduino (C/C++) maupun skrip MicroPython untuk ESP32 dan ESP8266 tanpa perlu berpindah aplikasi.
- **Portabel & Siap Dibagikan**: Simpan seluruh proyek beserta pustaka khususnya ke dalam satu berkas proyek `.iskakino` yang ringkas.

---

## Fitur-Fitur Utama

- **100% Offline-First**:
  - Kompiler dan uploader terintegrasi langsung tanpa bergantung pada koneksi internet saat menulis, memeriksa (Verify), maupun mengunggah program (Upload).
  - Runtime WebView2 sudah disertakan di dalam installer untuk komputer offline yang belum memilikinya.
- **Dukungan Lengkap Board & Bahasa**:
  - **C++ (Arduino)**: Arduino AVR (Uno, Nano, Mega 2560, Leonardo, Pro Mini), ESP8266 (NodeMCU, Wemos D1 Mini, Generic), dan ESP32 (Dev Module, S2, S3, C3).
  - **Python (MicroPython)**: Khusus ESP32 dan ESP8266 lengkap dengan fitur flash firmware MicroPython, pemeriksaan sintaksis, eksekusi interaktif, dan transfer berkas ke board.
- **Editor Kode Modern & Nyaman**:
  - Pewarnaan sintaksis otomatis (C++, Python, JSON), lipat blok kode, pencarian & ganti teks, pelengkap kode, serta pilihan tema gelap dan terang yang nyaman di mata.
  - Kumpulan contoh program bawaan siap pakai serta penjelajah contoh kode dari pustaka yang terpasang.
- **Format Proyek Portabel (`.iskakino`)**:
  - Mengemas kode sumber, konfigurasi board, dan pustaka proyek menjadi satu berkas `.iskakino` yang mudah disimpan, dicadangkan, atau dibagikan ke siswa/rekan tim.
- **Manajer Pustaka (Library Manager)**:
  - Kelola pustaka terpasang, cari dari katalog offline ribuan pustaka Arduino, atau impor pustaka baru dari arsip ZIP, folder lokal, maupun URL GitHub saat online.
- **Manajer Driver USB & Board**:
  - Deteksi otomatis chip USB-to-Serial yang terhubung (CH340/CH341, CH343/CH9102, CP210x, FTDI, Arduino Native, Espressif Native USB) lengkap dengan tombol **Pasang Driver** satu klik.
  - Pembaruan indeks board dan core secara opsional saat komputer terhubung ke internet.
- **Serial Monitor & Serial Plotter Terintegrasi**:
  - Pantau komunikasi serial perangkat secara langsung (300 hingga 2.000.000 baud), fitur autoscroll, timestamp, grafik pembacaan sensor (*plotter*), serta pemutusan port otomatis sebelum proses upload.
- **Asisten AI Terintegrasi (Opsional)**:
  - Mendukung asisten AI **100% offline** menggunakan model lokal (seperti Ollama, LM Studio, atau server lokal kompatibel OpenAI) serta dukungan API cloud opsional jika ingin digunakan saat online.

---

## Unduhan

Unduh berkas installer dari halaman **[Releases](https://github.com/iskakfatoni/IskakINO-IDE-Releases/releases/latest)**:

| Berkas | Keterangan | Wajib / Opsional |
| :--- | :--- | :--- |
| `IskakINO-IDE_1.0.0_x64-Setup.exe` | Installer inti (Aplikasi IDE, kompiler dasar, pustaka bawaan, driver USB, WebView2) | **Wajib** |
| `iskakino-avr.bin` | Paket dukungan board **Arduino AVR** (Uno, Nano, Mega, Leonardo, dll.) | Opsional (pilih sesuai kebutuhan) |
| `iskakino-esp8266.bin` | Paket dukungan board **ESP8266** (NodeMCU, Wemos D1 Mini, dll.) | Opsional (pilih sesuai kebutuhan) |
| `iskakino-esp32.bin` | Paket dukungan board **ESP32** (ESP32, S2, S3, C3) | Opsional (pilih sesuai kebutuhan) |
| `iskakino-python.bin` | Paket **Python 3.14 & Firmware MicroPython** (untuk ESP32/ESP8266) | Opsional (pilih sesuai kebutuhan) |
| `SHA256SUMS.txt` | Daftar checksum SHA-256 untuk verifikasi keutuhan berkas | Opsional |

> Anda cukup mengunduh `IskakINO-IDE_1.0.0_x64-Setup.exe` ditambah berkas `.bin` untuk jenis board yang Anda gunakan saja (tidak harus mengunduh semuanya jika hanya memakai Arduino Uno, misalnya).

---

## Panduan Instalasi

1. Unduh `IskakINO-IDE_1.0.0_x64-Setup.exe` beserta berkas `.bin` yang diinginkan dari halaman **[Releases](https://github.com/iskakfatoni/IskakINO-IDE-Releases/releases/latest)**.
2. Simpan semua berkas hasil unduhan **di folder yang sama** (misalnya langsung di folder `Downloads`, atau letakkan berkas `.bin` di dalam subfolder `modules\` di samping `Setup.exe`).
3. Jalankan `IskakINO-IDE_1.0.0_x64-Setup.exe` dan pilih komponen yang ingin dipasang.
   - Komponen yang berkas `.bin`-nya tidak Anda unduh akan otomatis dinonaktifkan sehingga instalasi tetap berjalan lancar.
   - Installer otomatis mengaktifkan dukungan path panjang Windows (`LongPathsEnabled`) dan memasang WebView2 Runtime bila komputer belum memilikinya.
4. Setelah selesai, buka **IskakINO-IDE**. Jika port COM board belum terdeteksi saat mencolokkan kabel USB, buka menu **Driver & Board Manager** di sisi kiri lalu klik **Pasang Driver**.

### Tips Penggunaan di Windows
- Disarankan menyimpan folder proyek di jalur yang pendek (misalnya `C:\IskakINO\Projects\` atau `D:\Projects\`) untuk kompatibilitas terbaik dengan toolchain kompilasi ESP32/ESP8266.

---

## Persyaratan Sistem
- **Sistem Operasi**: Windows 10 atau Windows 11 (**64-bit / x64**)
- **RAM**: Minimal 4 GB (disarankan 8 GB untuk kompilasi ESP32 yang lebih cepat)
- **Ruang Penyimpanan**: Sekitar 1 GB – 5 GB tergantung paket board (`.bin`) yang dipasang
- **Hak Akses**: Hak Administrator saat instalasi awal dan pemasangan driver USB

---

## Verifikasi Integritas Berkas (Opsional)
Setelah mengunduh, Anda dapat memeriksa kecocokan hash SHA-256 dengan `SHA256SUMS.txt` melalui PowerShell:
```powershell
Get-FileHash IskakINO-IDE_1.0.0_x64-Setup.exe -Algorithm SHA256
```

---

## Lisensi
Didistribusikan di bawah [MIT License](LICENSE).
