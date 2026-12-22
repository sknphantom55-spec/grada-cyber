# GRADA CYBER - Web OSINT & Auto Exploit

**Developer:** ZEKAI  
**Org:** GRADA SIBER NUSANTARA  
**Status:** 85% Development  
**Platform:** Linux (Debian/Ubuntu/Kali)

---

## Apa Itu GRADA CYBER?

GRADA CYBER adalah tools web OSINT (Open Source Intelligence) dan auto exploit scanner untuk pengujian keamanan web. Tools ini menggabungkan crawling, deteksi file sensitif, verifikasi multi-stage, dan exploit otomatis dalam satu engine sequential berbasis request-budget.

Tools ini bukan scanner biasa — setiap temuan wajib lolos verifikasi berlapis sebelum masuk laporan final. Temuan yang gagal verifikasi dipindahkan ke `unverified.txt`, sehingga false positive ditekan semaksimal mungkin.

---

## Cara Kerja (Arsitektur)

GRADA CYBER bekerja dalam 8 tahap berurutan:

### 1. Dependency Check
Memeriksa dan menginstal otomatis:
- `curl`, `python3`, `git`, `openssl`, `jq`, `nmap`
- Python: `requests`, `beautifulsoup4`, `urllib3`, `lxml`

### 2. Target Validation
- Meminta URL target
- Auto-prefix `https://` jika format tidak lengkap
- Cek koneksi (HTTP status)
- Deteksi WAF (Cloudflare, Akamai, AWS WAF, Sucuri, Imperva, ModSecurity)

### 3. Sensitive Path Probing
Memeriksa 100+ path sensitif dengan signature matching — bukan sekadar status 200:

| Path | Signature yang dicek |
|------|---------------------|
| `/.env` | `APP_KEY`, `DB_PASSWORD`, `DB_HOST` |
| `/.git/config` | `[core]`, `repositoryformatversion` |
| `/wp-config.php` | `DB_NAME`, `DB_PASSWORD` |
| `/db.sql`, `/dump.sql` | `INSERT INTO`, `CREATE TABLE` |
| `/phpinfo.php` | `PHP Version`, `php.ini` |
| `/swagger.json` | `swagger`, `paths` |
| `/credentials.json` | `private_key`, `client_email` |
| `/server-status` | `Apache Server Status` |

### 4. Multi-Stage Verification (Anti False Positive)
Setiap temuan diverifikasi ulang:

**SQL Injection** — 3 tahap:
1. Error-based: kirim `'` → cek error MySQL/PgSQL/SQLite/ORA
2. Boolean-based: bandingkan `' AND '1'='1` vs `' AND '1'='2` → selisih panjang > 100 byte
3. Time-based: `' AND SLEEP(3)-- -` → selisih waktu > 2.5 detik

**XSS** — 2 token acak:
- Kirim payload dengan token random 2x
- Token harus muncul utuh tanpa encoding
- Harus berada di context executable (`<script>` atau `onerror=`)
- Kalau hanya muncul 1x → `unverified`

**Login Success** — 4 syarat:
- Respons valid vs invalid harus berbeda (status/length)
- Harus ada cookie baru
- Halaman tujuan harus punya marker login (`logout`, `dashboard`, `profile`)
- Tidak boleh kembali ke form login

**Admin Dashboard** — 4 syarat:
- Tidak ada `<input type="password">` (bukan halaman login)
- Marker admin ditemukan minimal 2
- Ada navigasi admin (`href` mengandung `admin`/`dashboard`/`panel`)
- Ukuran body > 800 byte

**Database Dump** — scoring:
- `CREATE TABLE` ditemukan: +2
- `INSERT INTO` ditemukan: +2
- Multi-table: +2
- Email ditemukan: +1
- Field password: +1
- Size > 500 byte: +1
- Score ≥ 5 baru dianggap verified

**Backdoor / Shell** — 2x exec proof:
- Response harus mengandung `<?php` + fungsi eksekusi (`eval`, `system`, `shell_exec`, `passthru`, `exec`)
- Kirim `echo TOKEN_RANDOM` 2x → token harus muncul di respons 2x

**WAF Bypass** — 6 variasi header:
- `X-Forwarded-For: 127.0.0.1`
- `X-Originating-IP: 127.0.0.1`
- `X-Remote-IP: 127.0.0.1`
- `X-Original-URL: /admin`
- `X-Rewrite-URL: /admin`
- `X-Custom-IP-Authorization: 127.0.0.1`
- Bypass hanya diakui jika respons benar-benar berisi konten nyata (bukan halaman error)

### 5. Crawler Sequential
- Mode sequential (bukan thread pool) — 1 request per waktu
- Delay default 0.8 detik + random jitter
- Request budget default 100 — crawl berhenti saat budget habis
- Auto backoff jika target balas 429/503 (delay dinaikkan 2x, max 3s)
- Ekstrak: link internal, form, parameter, email, file JS

### 6. Form Testing
Untuk setiap form ditemukan:
- XSS test (multi-token)
- SQLi test (error/boolean/time)
- Credential brute (10 pasang default: `admin:admin`, `admin:password`, `root:root`, dll)
- Auth bypass SQL (6 payload: `admin' --`, `' OR '1'='1`, dll)
- Shell upload (PHP payload polyglot GIF89a)

### 7. External Tools (Opsional)
- `sqlmap` — dump database untuk SQLi verified
- `whatweb` — fingerprint teknologi
- `ffuf`, `nuclei`, `nikto` — di-skip pada mode sequential (terlalu agresif)

### 8. GitHub Developer Discovery
- Cek `/.git/config` → ambil email/URL repo
- Search GitHub API: repo & commit terkait domain
- Enrich profil developer

---

## Output Files

Semua hasil disimpan di folder `grada_cyber_out/`:

| File | Isi |
|------|-----|
| `leaks.txt` | File sensitif terverifikasi (dengan konten) |
| `urls.txt` | Daftar URL hasil crawl |
| `keyword_hits.txt` | URL dengan keyword sensitif |
| `extras.txt` | Email, parameter, form, JS |
| `admin_leaks.txt` | Admin dashboard bocor |
| `database_dump.txt` | Dump database verified |
| `exploit_log.txt` | Log semua exploit hit |
| `verified_data.txt` | Ringkasan hasil verifikasi final |
| `backdoor_shell.txt` | Backdoor & shell upload |
| `bug_report.txt` | Bug & celah umum |
| `waf_bypass.txt` | WAF bypass berhasil |
| `advanced_injection.txt` | Log injection lanjutan |
| `developer_found.txt` | Developer discovery |
| `creds_found.txt` | Credential verified |
| `api_endpoints.txt` | Endpoint API verified |
| `auth_bypass.txt` | Login bypass verified |
| `unverified.txt` | Temuan gagal validasi |
| `validation_detail.txt` | Bukti multi-stage verification |
| `github.txt` | Hasil GitHub search |
| `grada_cyber.txt` | Laporan lengkap |

### Cara Membaca Hasil

**verified_data.txt — HASIL FINAL**

Hanya berisi temuan yang lolos verifikasi multi-stage:

```
[DB VERIFIED]
https://target.com/db.sql size=10240 score=6 reasons=['tables=3', 'inserts=12', 'multi-table']

[CREDENTIALS VERIFIED]
https://target.com/admin/login.php | admin:admin123 | new_cookie=True status_diff=True

[SQLI VERIFIED]
https://target.com/search (time-based(3.1s))
```

**unverified.txt — GAGAL VERIFIKASI**

```
UNVERIFIED-XSS: https://target.com/comment reason=token-grada1234xss-missing
UNVERIFIED-SQLI: https://target.com/search reason=no-proof
UNVERIFIED-ADMIN: https://target.com/admin reason=markers=1 pass_form=True nav=False
```

**validation_detail.txt — BUKTI VERIFIKASI**

```
[SQLI] https://target.com/search BOOLEAN-DIFF confirmed lenT=1024 lenF=891
[XSS] https://target.com/comment DOUBLE-TOKEN CONFIRMED (grada1234xss,grada5678xss)
[LOGIN] https://target.com/admin CONFIRMED user=admin new_cookies=['PHPSESSID']
```

---

## Konfigurasi

Edit variabel di bagian atas `grada_cyber.sh`:

```bash
MAX_PAGES=100          # BUDGET TOTAL REQUEST (bukan jumlah halaman)
MAX_CRAWL_DEPTH=3      # Kedalaman crawl
WORKERS=1              # Sequential (dicatat, tidak dipakai thread)
DELAY=0.8              # Delay antar request (detik)
TIMEOUT=15             # Timeout per request
KEYWORDS="admin,login,password,..."  # Keyword scan
```

**Target lambat:**

```bash
DELAY=2.0
TIMEOUT=30
MAX_PAGES=50
```

**Target cepat (internal lab):**

```bash
DELAY=0.2
TIMEOUT=10
MAX_PAGES=500
```

---

## Disclaimer

Tools ini hanya untuk:
- Pengujian keamanan yang sah (authorized penetration testing)
- Edukasi dan penelitian keamanan
- Bug bounty (dengan izin program)

Penggunaan terhadap sistem tanpa izin tertulis adalah ilegal.  
Developer tidak bertanggung jawab atas penyalahgunaan.

---

## Lisensi

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.

---

# Buat Jalanin

## Instalasi Debian & Ubuntu

### Debian 12 (Bookworm) / Debian 11 (Bullseye)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl python3 python3-pip git openssl jq nmap
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install requests beautifulsoup4 urllib3 lxml
# Jika error "externally-managed-environment":
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

### Ubuntu 22.04 LTS / Ubuntu 24.04 LTS

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl python3 python3-pip git openssl jq nmap
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install requests beautifulsoup4 urllib3 lxml
# Jika error "externally-managed-environment" (Ubuntu 24.04+):
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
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

### Debian/Ubuntu Minimal (VPS / Container)

```bash
apt update
apt install -y curl python3 python3-pip git openssl jq nmap ca-certificates
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

### Termux (Android)

```bash
pkg update && pkg upgrade -y
pkg install -y curl python git openssl jq nmap
git clone https://github.com/USERNAME/grada-cyber.git
cd grada-cyber
chmod +x grada_cyber.sh
pip install requests beautifulsoup4 urllib3 lxml
bash grada_cyber.sh
```

> Catatan Termux: `nmap` di Termux butuh `pkg install nmap` dan mungkin tidak semua fitur jalan. Script tetap jalan tanpa `nmap`.

---

## Cara Menjalankan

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

```bash
# Laporan lengkap
cat grada_cyber

# Hasil verifikasi final (paling penting)
cat grada_cyber_out/verified_data.txt

# Bukti verifikasi multi-stage
cat grada_cyber_out/validation_detail.txt

# Temuan yang gagal validasi
cat grada_cyber_out/unverified.txt

# Dump database (jika ada)
cat grada_cyber_out/database_dump.txt

# Credentials berhasil
cat grada_cyber_out/creds_found.txt

# Admin dashboard bocor
cat grada_cyber_out/admin_leaks.txt
```

---

## Troubleshooting Debian & Ubuntu

### Error: `externally-managed-environment`

Debian 12+ dan Ubuntu 24.04+ memblokir `pip install` global.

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

---

**GRADA SIBER NUSANTARA**  
Developer: ZEKAI  
Status: 85% Development
