---

## Instalasi untuk Debian & Ubuntu

### Debian 12 (Bookworm) / Debian 11 (Bullseye)

```bash
# 1. Update sistem
sudo apt update && sudo apt upgrade -y

# 2. Install dependency dasar
sudo apt install -y curl python3 python3-pip git openssl jq nmap

# 3. Clone repo
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber

# 4. Beri izin eksekusi
chmod +x grada_cyber.sh

# 5. Install Python library
pip3 install requests beautifulsoup4 urllib3 lxml

# Jika muncul error "externally-managed-environment" (Debian 12+):
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml

# 6. Jalankan
bash grada_cyber.sh
```

### Ubuntu 22.04 LTS / Ubuntu 24.04 LTS

```bash
# 1. Update sistem
sudo apt update && sudo apt upgrade -y

# 2. Install dependency dasar
sudo apt install -y curl python3 python3-pip git openssl jq nmap

# 3. Clone repo
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber

# 4. Beri izin eksekusi
chmod +x grada_cyber.sh

# 5. Install Python library
pip3 install requests beautifulsoup4 urllib3 lxml

# Jika muncul error "externally-managed-environment" (Ubuntu 24.04+):
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml

# 6. Jalankan
bash grada_cyber.sh
```

### Ubuntu 20.04 LTS

```bash
sudo apt update
sudo apt install -y curl python3 python3-pip git openssl jq nmap
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

> **Catatan:** Ubuntu 20.04 belum kena `externally-managed-environment`, jadi `pip3 install` biasa sudah cukup.

### Kali Linux / Parrot OS

```bash
sudo apt update
sudo apt install -y curl python3 python3-pip git openssl jq nmap
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

Kali biasanya sudah punya sebagian besar tools (`nmap`, `curl`, `git`) terinstal.

### Debian/Ubuntu Minimal (VPS / Container)

Untuk lingkungan minimal tanpa GUI:

```bash
apt update
apt install -y curl python3 python3-pip git openssl jq nmap ca-certificates
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

---

## Cara Menjalankan Tools

### Langkah 1 — Jalankan Script

```bash
bash grada_cyber.sh
```

Atau jika sudah `chmod +x`:

```bash
./grada_cyber.sh
```

### Langkah 2 — Masukkan Target

Script akan menampilkan prompt:

```
  [?] Masukkan link target (contoh: https://gradasibernusantara.go.id)
      Format: http:// atau https:// ...
  
  target> 
```

Ketik target lalu tekan Enter. Contoh:

```
target> https://example.com
```

Aturan format:
| Input | Hasil |
|-------|-------|
| `https://example.com` | valid langsung |
| `http://example.com` | valid langsung |
| `example.com` | auto jadi `https://example.com` |
| `example` | ditolak, minta ulang |

### Langkah 3 — Tunggu Proses

Script akan berjalan otomatis melalui 8 tahap:

```
  [PING]  cek target https://example.com...
  [STATUS] [✓] https://example.com ONLINE (HTTP 200)
  [WAF]   [!] terdeteksi: Cloudflare
  [PROBE] 100 path -> https://example.com (budget=100)
  [FOUND] [✓] https://example.com/.env  (2341b)
  ...
  [CRAWL] mulai crawl sequential dari https://example.com (delay=0.8s, budget=100)
  [URL]   [✓] https://example.com/ (5432b) req=1/100
  ...
  ============== GRADA CYBER SUMMARY ==============
    target   : https://example.com  (ONLINE)
    waf      : Cloudflare
    mode     : sequential (workers=1, delay=0.80s)
    budget   : 100/100 requests
    pages    : 23
    leaks    : 4
    api      : 2 (verified)
    admin    : 1 (verified)
    database : 1 (verified)
    creds    : 2 (verified)
    authbp   : 1 (verified)
    sqli     : 1 (verified)
    xss      : 2 (verified)
    shell    : 0 (verified)
    backdoor : 0 (verified)
    bugs     : 5
    unverified: 3
  ================================================
  
  LAPORAN LENGKAP : ./grada_cyber
  UNVERIFIED      : ./grada_cyber_out/unverified.txt
  VALIDATION LOG  : ./grada_cyber_out/validation_detail.txt
  STATUS          : 80% DEVELOPMENT
```

### Langkah 4 — Baca Hasil

Semua hasil tersimpan di folder `grada_cyber_out/`.

**Lihat laporan lengkap:**
```bash
cat grada_cyber
```

**Lihat hasil verifikasi final (paling penting):**
```bash
cat grada_cyber_out/verified_data.txt
```

**Lihat bukti verifikasi multi-stage:**
```bash
cat grada_cyber_out/validation_detail.txt
```

**Lihat temuan yang gagal validasi:**
```bash
cat grada_cyber_out/unverified.txt
```

**Lihat dump database (jika ada):**
```bash
cat grada_cyber_out/database_dump.txt
```

**Lihat credentials yang berhasil:**
```bash
cat grada_cyber_out/creds_found.txt
```

**Lihat admin dashboard yang bocor:**
```bash
cat grada_cyber_out/admin_leaks.txt
```

---

## Contoh Penggunaan Nyata

### Contoh 1 — Scan target HTTPS

```bash
bash grada_cyber.sh
# target> https://target.com
```

### Contoh 2 — Scan target HTTP

```bash
bash grada_cyber.sh
# target> http://target.com
```

### Contoh 3 — Scan tanpa prefix

```bash
bash grada_cyber.sh
# target> target.com
# (auto menjadi https://target.com)
```

### Contoh 4 — Scan dari VPS remote

```bash
ssh user@vps
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

### Contoh 5 — Scan dari Termux (Android)

```bash
pkg update && pkg upgrade -y
pkg install -y curl python git openssl jq nmap
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip install requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

> **Catatan Termux:** `nmap` di Termux butuh `pkg install nmap` dan mungkin tidak semua fitur jalan. Script tetap jalan tanpa `nmap` (step nmap di-skip otomatis).

---

## Troubleshooting Debian & Ubuntu

### Error: `externally-managed-environment`

**Penyebab:** Debian 12+ dan Ubuntu 24.04+ memblokir `pip install` global.

**Solusi 1 — pakai `--break-system-packages`:**
```bash
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
```

**Solusi 2 — pakai venv:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

**Solusi 3 — pakai apt untuk semua:**
```bash
sudo apt install -y python3-requests python3-bs4 python3-urllib3 python3-lxml
```

### Error: `python3-pip: command not found`

```bash
sudo apt install -y python3-pip
```

### Error: `nmap: command not found`

```bash
sudo apt install -y nmap
```

Script tetap jalan tanpa nmap — hanya step nmap yang di-skip.

### Error: `jq: command not found`

```bash
sudo apt install -y jq
```

### Error: `sqlmap: command not found`

sqlmap opsional. Jika mau install:

```bash
sudo apt install -y sqlmap
```

Atau via pip:

```bash
pip3 install --break-system-packages sqlmap
```

### Error: `Permission denied` saat jalankan script

```bash
chmod +x grada_cyber.sh
```

### Error: `curl: (6) Could not resolve host`

Cek koneksi internet dan DNS:

```bash
ping 8.8.8.8
cat /etc/resolv.conf
```

### Error: `TARGET TIDAK BISA DIKUNJUNGI`

Target down, firewall, atau butuh VPN. Cek manual:

```bash
curl -I https://target.com
```

### Script berhenti di tengah jalan

Kemungkinan budget habis (`MAX_PAGES=100`). Naikkan di script:

```bash
MAX_PAGES=500
```

Atau turunkan delay agar lebih cepat:

```bash
DELAY=0.3
```

### Scan terlalu lambat

Turunkan delay dan naikkan timeout:

```bash
DELAY=0.3
TIMEOUT=10
```

### Target memblokir (429 / 503)

Script otomatis backoff. Jika tetap diblokir, naikkan delay:

```bash
DELAY=2.0
```

Atau ganti User-Agent di bagian `UAS` di script.

---

## Ringkasan Cepat

| Langkah | Perintah |
|---------|----------|
| Install dependency (Debian/Ubuntu) | `sudo apt install -y curl python3 python3-pip git openssl jq nmap` |
| Install Python lib | `pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml` |
| Clone repo | `git clone https://github.com/USERNAME/grada-cyber.git` |
| Masuk folder | `cd grada-cyber` |
| Beri izin | `chmod +x grada_cyber.sh` |
| Jalankan | `bash grada_cyber.sh` |
| Masukkan target | `https://target.com` |
| Baca laporan | `cat grada_cyber` |
| Baca hasil verified | `cat grada_cyber_out/verified_data.txt` |
