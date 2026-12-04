Blok di jawaban sebelumnya sebenarnya memang **satu file `README.md` utuh**, hanya saja karena di dalamnya terdapat blok perintah terminal (````bash ... ````), tampilan Markdown di chat memecahnya secara visual.

Agar Anda tidak perlu *copy-paste* manual yang rawan terpotong, jalankan **satu perintah berikut di Web Terminal** Anda. Perintah ini langsung membuatkan satu file fisik utuh bernama **`README.md`** di penyimpanan internal ponsel Anda (`/sdcard/README.md`) sekaligus di dalam `~/server-workspace/README.md`—sehingga Anda tinggal langsung mengunggah file `/sdcard/README.md` tersebut ke GitHub lewat browser:

```bash
cat << 'EOF' > /sdcard/README.md
# NEURAL NODE • Android Root Server & Encrypted Gateway

> **System Context & Technical Documentation (`pnecorich 2026`)**
> Dokumen ini memuat arsitektur lengkap, daftar layanan PM2, mekanisme keamanan AES-256-GCM, prosedur *backup/restore*, serta perintah pemeliharaan untuk infrastruktur server Android berbasis Termux + Cloudflare Quick Tunnel + GitHub Pages.

---

## 1. Ringkasan Arsitektur Sistem

Sistem ini mengubah ponsel Android menjadi *headless server* 24/7 yang dapat diakses dari mana saja tanpa IP publik statis dan tanpa biaya sewa VPS, menggunakan arsitektur terpisah antara **Portal Statis Publik** dan **Node Server Lokal**:

1. **Frontend Gateway (GitHub Pages — `https://pnecorich.github.io/node/`)**
   * Berjalan 100% di sisi klien (*client-side browser*) menggunakan `index.html` bergaya antarmuka *game lobby* (60 FPS HTML5 Canvas + HUD).
   * Mendukung deteksi otomatis *dual custom wallpaper* (`bg-mobile.webp`/`bg-mobile.jpg` untuk layar potret ponsel dan `bg-pc.webp`/`bg-pc.jpg` untuk layar lanskap PC) dengan efek animasi *breathing zoom*.
   * Mengambil payload terenkripsi dari `status.json` secara *real-time* dan mendekripsinya langsung di browser menggunakan **Web Crypto API (`PBKDF2` + `AES-256-GCM`)** dengan PIN 4-digit (`8888`).
2. **Backend Node (Ponsel Android • Termux + PM2)**
   * Menjalankan **NOC Dashboard + Workspace File Manager** (Port `8080`) dan **Web Terminal / Root Shell** (Port `7681`).
   * Mengekspos kedua layanan lokal ke internet publik menggunakan **Cloudflare Quick Tunnel (`cloudflared`)**.
   * Menjalankan skrip penjaga otomatis (**`~/server-workspace/github-sync.js`**) setiap 25 detik yang bertindak sebagai *Auto-Healer Watchdog* sekaligus *GitHub API Syncer*.

---

## 2. Inventaris Layanan PM2 & Port Lokal

Seluruh proses di Termux dikelola oleh **PM2** (`pm2 list`):

| Nama Proses PM2 | Target / Port | Peran & Keterangan Teknis |
| :--- | :--- | :--- |
| **`dashboard`** | `127.0.0.1:8080` | NOC Dashboard (pemantau CPU/RAM/suhu/jaringan) & *Workspace File Manager* / *Live Code Editor*. |
| **`terminal`** | `127.0.0.1:7681` | Web Terminal (`ttyd`) untuk akses perintah shell jarak jauh lewat browser. |
| **`tunnel-dash`** | `http://127.0.0.1:8080` | Cloudflare Quick Tunnel menuju NOC Dashboard. URL dicatat di `~/.pm2/logs/tunnel-dash-error.log`. |
| **`tunnel-term`** | `http://127.0.0.1:7681` | Cloudflare Quick Tunnel menuju Web Terminal. URL dicatat di `~/.pm2/logs/tunnel-term-error.log`. |
| **`gh-sync`** | Background Worker | Menjalankan `~/server-workspace/github-sync.js` (siklus 25 detik). Memantau kesehatan tunnel, menyembuhkan tunnel mati dengan jeda 5 detik, mengenkripsi URL baru, dan melakukan `PUT` ke `status.json` via GitHub REST API. |

---

## 3. Struktur File & Direktori Penting

```text
~/
├── .bashrc                               # Auto-start: termux-wake-lock & pm2 resurrect saat buka Termux
├── .termux/boot/start-node.sh            # Auto-boot: sleep 10, wake-lock & pm2 resurrect saat HP menyala
├── .pm2/
│   ├── dump.pm2                          # Snapshot daftar proses PM2 yang disimpan via `pm2 save`
│   └── logs/
│       ├── tunnel-dash-error.log         # Sumber ekstraksi regex URL tunnel dashboard
│       └── tunnel-term-error.log         # Sumber ekstraksi regex URL tunnel terminal
└── server-workspace/
    ├── github-sync.js                    # Skrip Watchdog + Enkripsi AES-256-GCM + GitHub Sync
    ├── pkg-list.txt                      # Daftar paket Termux (`pkg list-installed`) untuk disaster recovery
    └── npm-list.txt                      # Daftar paket global NPM (`npm list -g`) untuk disaster recovery

/sdcard/
└── node-backup-stable.tar.gz             # Arsip snapshot seluruh konfigurasi & skrip server

```

---

## 4. Mekanisme Keamanan & Auto-Healer (`github-sync.js`)

1. **Enkripsi Zero-Knowledge di Repositori Publik:**
* Karena repositori GitHub bersifat publik, `github-sync.js` mengenkripsi objek JSON (`{ dash, term, updated }`) sebelum diunggah ke `status.json` menggunakan **AES-256-GCM** dengan derivasi kunci **PBKDF2** (100.000 iterasi, SHA-256, `salt` 16-byte acak, `iv` 12-byte acak).
* Tanpa PIN yang benar di `index.html`, URL `*.trycloudflare.com` tidak pernah terekspos ke publik.


2. **Self-Healing Watchdog & Staggered Delay:**
* Pada Android/Termux, proses `cloudflared` terkadang mengalami *zombie state* (`status: online`, tetapi `pid: N/A` dan `mem: 0b`) akibat perubahan jaringan atau *rate-limit* Cloudflare.
* Setiap 25 detik, `gh-sync` memeriksa output `pm2 jlist`. Jika ada tunnel yang `pid`-nya hilang atau tidak `online`, skrip otomatis melakukan `pm2 delete` dan `pm2 start` ulang.
* Jika lebih dari satu tunnel mati bersamaan, skrip menerapkan **jeda 5 detik (`setTimeout`)** antar-permintaan tunnel agar tidak memicu *rate-limit* dari server edge Cloudflare.


3. **Perilaku Perpindahan Jaringan (Wi-Fi ↔ Data Seluler):**
* Selama proses Termux tidak ditutup paksa, koneksi *outbound* `cloudflared` otomatis menyambung ulang tanpa mengubah URL `trycloudflare.com`. URL hanya berubah apabila proses tunnel di-restart, mengalami *crash*, atau ponsel mengalami *reboot*.



---

## 5. Kumpulan Perintah Pemeliharaan (CLI Cheat Sheet)

### A. Pemantauan & Diagnostik Harian

```bash
# Cek status seluruh layanan (pastikan PID berupa angka & MEM > 0b)
pm2 list

# Cek log aktivitas sinkronisasi GitHub & Watchdog
pm2 logs gh-sync --nostream --lines 20

# Cek URL tunnel terbaru langsung dari file log
grep -o "https://[a-zA-Z0-9.-]*\.trycloudflare\.com" ~/.pm2/logs/tunnel-dash-error.log | tail -n 1
grep -o "https://[a-zA-Z0-9.-]*\.trycloudflare\.com" ~/.pm2/logs/tunnel-term-error.log | tail -n 1

```

### B. Perbaikan Manual & Penyimpanan Konfigurasi

```bash
# Restart skrip sinkronisasi (misal setelah mengganti GITHUB_TOKEN atau ACCESS_PIN)
pm2 restart gh-sync

# Memulihkan tunnel dashboard yang macet secara manual
pm2 delete tunnel-dash && pm2 start cloudflared --name "tunnel-dash" -- tunnel --url [http://127.0.0.1:8080](http://127.0.0.1:8080) && pm2 save

# Memulihkan tunnel terminal yang macet secara manual
pm2 delete tunnel-term && pm2 start cloudflared --name "tunnel-term" -- tunnel --url [http://127.0.0.1:7681](http://127.0.0.1:7681) && pm2 save

# Simpan titik konfigurasi PM2 terbaru (wajib dijalankan setiap ada perubahan layanan)
pm2 save

```

### C. Konfigurasi Auto-Start & Auto-Boot

```bash
# Pastikan auto-resurrect aktif saat membuka aplikasi Termux
grep -qxF 'pm2 resurrect' ~/.bashrc || printf '\ntermux-wake-lock\npm2 resurrect\n' >> ~/.bashrc

# Pastikan skrip Termux:Boot tersedia untuk auto-start saat ponsel menyala
mkdir -p ~/.termux/boot && printf '#!/data/data/com.termux/files/usr/bin/sh\ntermux-wake-lock\nsleep 10\npm2 resurrect\n' > ~/.termux/boot/start-node.sh && chmod +x ~/.termux/boot/start-node.sh

```

---

## 6. Prosedur Backup & Disaster Recovery (Snapshot)

### Membuat Snapshot Backup Terbaru ke `/sdcard/`

Jalankan perintah ini setiap kali selesai melakukan perubahan besar yang sudah terbukti stabil:

```bash
pm2 save && \
pkg list-installed > ~/server-workspace/pkg-list.txt && \
npm list -g --depth=0 > ~/server-workspace/npm-list.txt && \
tar -czf /sdcard/node-backup-stable.tar.gz -C ~ server-workspace .pm2/dump.pm2 .bashrc .termux/boot 2>/dev/null && \
ls -lh /sdcard/node-backup-stable.tar.gz

```

### Skenario 1: Restore Konfigurasi (Saat Salah Edit Kode / Layanan Berantakan)

```bash
pm2 delete all && \
tar -xzf /sdcard/node-backup-stable.tar.gz -C ~ && \
pm2 resurrect && \
pm2 save

```

### Skenario 2: Restore Total dari Nol (Termux Baru / Paket Terhapus)

1. Berikan izin akses penyimpanan internal:
```bash
termux-setup-storage

```


2. Pasang kembali paket fondasi utama:
```bash
pkg update -y && pkg install -y nodejs cloudflared ttyd git openssh && npm install -g pm2

```


3. Ekstrak snapshot dan bangkitkan seluruh layanan:
```bash
tar -xzf /sdcard/node-backup-stable.tar.gz -C ~ && pm2 resurrect && pm2 save

```



*(Catatan: Periksa `~/server-workspace/pkg-list.txt` jika ada paket tambahan lain yang perlu dipasang ulang).*

---

## 7. Tips & Pengembangan Lanjutan

* **Custom Wallpaper Lobi (`index.html`):** Cukup unggah file gambar ke root repositori `pnecorich/node` tanpa mengubah kode HTML:
* Desktop (16:9): `bg-pc.webp` atau `bg-pc.jpg` (resolusi ideal `1920x1080`, ukuran `< 300 KB`).
* Mobile (9:19.5): `bg-mobile.webp` atau `bg-mobile.jpg` (resolusi ideal `1080x2160`, ukuran `< 250 KB`).


* **Rotasi Token GitHub:** Jika token API GitHub kedaluwarsa atau perlu diganti, buat *Personal Access Token (classic)* baru dengan izin **`repo`**, perbarui variabel `GITHUB_TOKEN` di `~/server-workspace/github-sync.js`, jalankan `pm2 restart gh-sync`, lalu buat ulang snapshot backup.
* **Rencana Pengembangan Website Publik (Hybrid Storage HP):** Dapat diperluas dengan menambahkan server statis/API lokal di ponsel (misalnya port `3000`) untuk menampung file media/gambar secara langsung di memori HP, lalu menyinkronkan URL tunnel-nya ke file publik `endpoint.json` di GitHub Pages terpisah.
EOF
cp /sdcard/README.md ~/server-workspace/README.md && ls -lh /sdcard/README.md

```

### Cara Upload ke GitHub dalam 10 Detik:
1. Setelah perintah di atas dijalankan, file utuh **`README.md`** sudah tersimpan di memori internal HP Anda (`/sdcard/README.md`) dan juga di dalam **Workspace File Manager** dashboard Anda (sehingga bisa Anda unduh langsung dari PC lewat tombol **Download** di dashboard).
2. Buka repositori **`[https://github.com/pnecorich/node](https://github.com/pnecorich/node)`**, klik **Add file ➜ Upload files**, pilih file **`README.md`** tersebut, lalu klik **Commit changes**.

```
