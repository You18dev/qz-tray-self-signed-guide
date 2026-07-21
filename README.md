# Panduan: Compile QZ Tray 2.1.1 dengan Self-Signed Certificate (Hilangkan Popup Permanen)

Tujuan: install QZ Tray versi 2.1.1 hasil compile sendiri, dengan sertifikat sendiri, supaya popup "Allow/Block" saat print tidak muncul lagi — permanen, tanpa bayar.

---

## Prasyarat

Install dulu di komputer Windows kamu:

| Tool | Versi | Link |
|---|---|---|
| JDK | AdoptOpenJDK **11 HotSpot** (bukan JDK 8 biasa — QZ Tray 2.1 butuh JavaFX yang biasanya tidak ada di OpenJDK 8 default) | https://adoptium.net/temurin/releases/?version=11 |
| Git | terbaru | https://git-scm.com/download/win |
| Apache Ant | terbaru | https://ant.apache.org/bindownload.cgi |
| NSIS | terbaru | https://nsis.sourceforge.io/Download |

> Catatan: OpenSSL **tidak perlu install terpisah** — Git for Windows sudah bundle OpenSSL di dalamnya. Lihat bagian "Setup OpenSSL" di bawah.

> Catatan: kalau nanti muncul error `package javafx.embed.swing does not exist` saat compile, itu tandanya JDK yang dipakai tidak include JavaFX — pastikan pakai AdoptOpenJDK 11 HotSpot, bukan JDK vendor lain.

### Install Apache Ant (dari file zip)

Apache Ant didistribusikan sebagai file zip, bukan installer — jadi harus di-extract manual dan environment variable-nya di-set sendiri.

1. Download zip Apache Ant dari https://ant.apache.org/bindownload.cgi (misal `apache-ant-1.10.x-bin.zip`)
2. Extract ke lokasi permanen, misalnya `C:\ant`
   - Pastikan strukturnya jadi `C:\ant\bin`, `C:\ant\lib`, dst — **bukan** `C:\ant\apache-ant-1.10.x\bin`. Kalau hasil extract ada folder tambahan di dalam, pindahkan isinya langsung ke `C:\ant`
3. Cek isi `C:\ant\bin` sudah ada file seperti `ant.bat`, `ant.cmd`, dll

### Set environment variable via GUI

Lebih aman pakai GUI dibanding `setx` di CMD, karena `setx` bisa gagal diam-diam kalau PATH sudah panjang (limit 1024 karakter).

1. Tekan tombol **Windows**, ketik `environment variables`, pilih **"Edit the system environment variables"**
2. Klik tombol **Environment Variables...**
3. **Tambah `ANT_HOME`** — di bagian **System variables**, klik **New**:
   - Variable name: `ANT_HOME`
   - Variable value: `C:\ant`
4. **Cek/tambah `JAVA_HOME`** — kalau belum ada, klik **New**:
   - Variable name: `JAVA_HOME`
   - Variable value: path ke folder JDK kamu, misal `C:\Program Files\Eclipse Adoptium\jdk-11.0.31.11-hotspot`
5. **Tambah ke `Path`** — cari variable `Path` di **System variables**, klik **Edit** → **New**, tambahkan baris:
   ```
   C:\ant\bin
   ```
6. Klik **OK** di semua dialog (jangan **Cancel**, atau perubahan tidak tersimpan)
7. **Tutup semua Command Prompt/PowerShell yang terbuka**, buka yang baru — environment variable baru cuma kebaca di sesi baru

Verifikasi:

```cmd
java -version
ant -version
git --version
```

Semua harus mengembalikan versi tanpa error.

### Setup OpenSSL (pakai bawaan Git, tidak perlu install terpisah)

Git for Windows sudah membawa OpenSSL di dalam instalasinya (dipakai Git sendiri untuk operasi HTTPS). Jadi tinggal ditambahkan ke PATH:

1. Cek dulu apakah ada di lokasi standar:
   ```cmd
   "C:\Program Files\Git\usr\bin\openssl.exe" version
   ```
   Kalau muncul versi (misal `OpenSSL 3.5.5 ...`), berarti sudah tersedia.
2. Tambahkan ke PATH lewat GUI (sama seperti langkah Ant di atas):
   - Buka **Environment Variables** → **Path** (System variables) → **Edit** → **New**
   - Tambahkan:
     ```
     C:\Program Files\Git\usr\bin
     ```
   - **OK** di semua dialog
3. **Tutup semua Command Prompt/PowerShell**, buka yang baru
4. Verifikasi:
   ```cmd
   openssl version
   ```
   Harus muncul versi OpenSSL tanpa error `'openssl' is not recognized...`

---

## Langkah 1 — Clone source code QZ Tray

```cmd
git clone https://github.com/qzind/tray
cd tray
```

**Cek dulu tag versi 2.1.1 benar-benar ada** sebelum checkout, supaya yakin nama tag-nya persis (tag di repo ini pakai prefix `v`, misal `v2.0.12`, bukan `2.0.12` polos):

```cmd
git tag -l "v2.1*"
```

Pastikan `v2.1.1` muncul di hasilnya. Kalau daftar tag kosong atau nama berbeda, jalankan `git tag -l --sort=-v:refname` untuk lihat semua tag yang tersedia dan sesuaikan.

Setelah yakin tag-nya ada, checkout:

```cmd
git checkout tags/v2.1.1 -b build-2.1.1
```

---

## Langkah 2 — Generate sertifikat self-signed (root CA sendiri)

Ini kunci utama supaya popup hilang permanen. Jalankan di folder terpisah (misal `C:\qz-cert`):

```cmd
mkdir C:\qz-cert
cd C:\qz-cert

openssl req -x509 -newkey rsa:2048 -keyout private-key.pem -out digital-certificate.txt -days 36500 -nodes -subj "/CN=Ali Personal Print/O=Personal/C=ID"
```

Penjelasan:
- `-days 36500` → berlaku ~100 tahun (praktis permanen)
- `private-key.pem` → **RAHASIA**, jangan pernah disebar atau di-commit ke Git publik
- `digital-certificate.txt` → ini yang nanti dipakai web app kamu untuk membuktikan diri ke QZ Tray

Simpan dua file ini baik-baik, kamu akan pakai lagi di Langkah 4 dan saat setup web app.

---

## Langkah 3 — Compile QZ Tray dengan certificate override

Kembali ke folder `tray`:

```cmd
cd C:\path\to\tray
ant nsis -Dauthcert.use=C:\qz-cert\digital-certificate.txt
```

> ⚠️ **Kalau pakai PowerShell** (bukan CMD biasa), argumen `-D...` **wajib dibungkus tanda kutip**, atau PowerShell akan salah mem-parsingnya — path certificate malah dianggap target tambahan, dan build akan gagal di akhir dengan error seperti:
> ```
> BUILD FAILED
> Target "C:\qz-cert\digital-certificate.txt" does not exist in the project "qz".
> ```
> Padahal exe-nya sudah ter-generate & di-sign duluan sebelum error itu muncul — jadi errornya menyesatkan (build sebenarnya berhasil, cuma command-nya yang salah format). Perbaikannya, di PowerShell jalankan:
> ```powershell
> ant nsis "-Dauthcert.use=C:\qz-cert\digital-certificate.txt"
> ```

Proses ini akan:
1. Compile source code QZ Tray
2. Menanamkan certificate kamu sebagai **trusted root**, menggantikan root certificate bawaan QZ Industries
3. Membungkusnya jadi installer `.exe` via NSIS

Kalau sukses, installer akan muncul di:

```
tray\out\qz-tray-community-2.1.1.exe
```

---

## Langkah 4 — Install QZ Tray hasil compile & Selesai

1. Jalankan `qz-tray-community-2.1.1.exe` yang baru dibuat, install seperti biasa (Next-Next-Finish)
2. Pastikan opsi **"Automatically start"** dicentang biar jalan otomatis saat Windows nyala
3. QZ Tray akan muncul di system tray (pojok kanan bawah)
4. Cara pakai dan tutorial lengkap bisa di lihat di https://qz.io/docs/getting-started

---

## Langkah 5 — Contoh setup signing di web app

Sampai Langkah 4, semua yang kita kerjakan ada di **komputer lokal** (compile QZ Tray, generate certificate). Mulai Langkah 5 ini, kita pindah konteks ke **sisi web app** — website yang nantinya dibuka user dan menekan tombol "Print".

QZ Tray butuh dua hal dari web app supaya bisa print **tanpa popup**:
1. **Certificate** (`digital-certificate.txt`) — dikirim ke QZ Tray sebagai bukti identitas
2. **Signature** — bukti bahwa request print ini benar-benar berasal dari pemegang certificate, dihasilkan dari `private-key.pem`

Supaya browser (JavaScript) bisa membaca kedua file itu, file-nya harus bisa diakses lewat URL — makanya ditaruh di **folder publik/static** dari web server kamu. Nama foldernya beda-beda tergantung stack:

| Stack | Folder publik biasanya di |
|---|---|
| Laravel | `public/` |
| Plain HTML/Nginx/Apache | `htdocs/`, `www/`, atau document root server |
| Node.js (Express) | folder yang di-serve lewat `express.static()` |
| React/Vue (build) | `public/` (Create React App/Vite) |

Jadi kalau domain kamu `https://example.com` dan file ditaruh di `public/qz-tray/digital-certificate.txt`, file itu bisa diakses browser lewat `https://example.com/qz-tray/digital-certificate.txt`.

> ⚠️ **Ini pendekatan "cepat untuk personal/testing"**, bukan yang paling aman. Karena `private-key.pem` ikut bisa diakses lewat URL publik, siapapun yang tahu URL-nya bisa mengambil private key itu. Untuk pemakaian pribadi/internal risikonya kecil, tapi kalau nanti dipakai banyak orang, pindahkan proses signing ke backend (lihat catatan di akhir langkah ini).

### 5.1 Upload certificate & private key ke folder publik

```
public/qz-tray/digital-certificate.txt
public/qz-tray/private-key.pem
```

(file ini yang sama persis dengan yang di-generate di Langkah 2, dan dipakai saat compile di Langkah 3 lewat `-Dauthcert.use=...`)

### 5.2 Tambahkan library `jsrsasign`

JavaScript tidak punya built-in RSA signing, jadi kita pakai library `jsrsasign` untuk proses signing di browser:

```html
<script src="https://cdn.jsdelivr.net/npm/jsrsasign@11.1.0/lib/jsrsasign-all-min.js"></script>
```

### 5.3 Contoh lengkap — halaman HTML standalone

Berikut contoh file HTML lengkap yang bisa langsung dites — meng-connect ke QZ Tray, ambil printer default, dan print tanpa popup. Sesuaikan path `qz-tray/qz-tray.js` dan `qz-tray/digital-certificate.txt` dengan lokasi file kamu:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>QZ Tray Test</title>
</head>
<body>
    <button id="btnPrint">Print Test</button>
    <pre id="log"></pre>

    <!-- 1. Library signing RSA -->
    <script src="https://cdn.jsdelivr.net/npm/jsrsasign@11.1.0/lib/jsrsasign-all-min.js"></script>

    <!-- 2. QZ Tray client library (download dari https://github.com/qzind/tray/tree/master/js) -->
    <script src="qz-tray/qz-tray.js"></script>

    <script>
        const logEl = document.getElementById('log');
        function log(msg) {
            console.log(msg);
            logEl.textContent += msg + "\n";
        }

        let qzCertificate = null;
        let qzPrivateKey = null;
        let qzCertReady = false;

        // Timestamp unik supaya browser selalu ambil file terbaru, bukan versi cache
        const qzCertVersion = Date.now();

        Promise.all([
            // Sesuaikan lokasi directory digital-certificate.txt
            fetch(`qz-tray/digital-certificate.txt?v=${qzCertVersion}`).then(res => {
                if (!res.ok) throw new Error(`Failed to load digital-certificate.txt (status ${res.status})`);
                return res.text();
            }),
            // Sesuaikan lokasi directory private-key.pem
            fetch(`qz-tray/private-key.pem?v=${qzCertVersion}`).then(res => {
                if (!res.ok) throw new Error(`Failed to load private-key.pem (status ${res.status})`);
                return res.text();
            })
        ]).then(([cert, key]) => {
            qzCertificate = cert;
            qzPrivateKey = key;
            qzCertReady = true;

            qz.security.setCertificatePromise(function(resolve, reject) {
                resolve(qzCertificate);
            });

            qz.security.setSignatureAlgorithm("SHA512"); // default QZ Tray

            qz.security.setSignaturePromise(function(toSign) {
                return function(resolve, reject) {
                    try {
                        const sig = new KJUR.crypto.Signature({ alg: "SHA512withRSA" });
                        sig.init(qzPrivateKey);
                        sig.updateString(toSign);
                        const hex = sig.sign();
                        resolve(stob64(hextorstr(hex)));
                    } catch (err) {
                        console.error('QZ Tray signing error:', err);
                        reject(err);
                    }
                };
            });

            log('Certificate & private key loaded.');
        }).catch((err) => {
            // Cert/key gagal di-load — jangan blokir apa-apa, cukup log.
            // QZ Tray akan fallback ke mode default (popup Allow/Block akan muncul).
            console.error('QZ Tray certificate/key load error, fallback to default mode:', err);
            log('Certificate load failed, will fallback to popup mode: ' + err.message);
        });

        // Fungsi untuk handle print button
        document.getElementById('btnPrint').addEventListener('click', function () {
            if (!qzCertReady) {
                console.warn('Certificate not ready yet — continuing anyway (popup may appear).');
            }

            (qz.websocket.isActive() ? Promise.resolve() : qz.websocket.connect())
                .then(() => qz.printers.getDefault())
                .then((printer) => {
                    if (!printer) throw new Error('No default printer found.');
                    log('Using printer: ' + printer);

                    const config = qz.configs.create(printer);
                    const data = [{
                        type: 'pixel',
                        format: 'html',
                        flavor: 'plain',
                        data: '<h1>Hello from QZ Tray</h1><p>Test print, no popup.</p>',
                    }];

                    return qz.print(config, data);
                })
                .then(() => log('Print sent successfully.'))
                .catch((err) => {
                    console.error(err);
                    log('Error: ' + err);
                });
        });
    </script>
</body>
</html>
```

### 5.4 Poin penting soal urutan loading

- Script certificate/signing harus di-load **sebelum** tombol print ditekan — karena proses fetch certificate itu **async** (butuh waktu), pastikan ada pengecekan seperti `qzCertReady` di atas
- Kalau certificate gagal di-load (misal file belum ke-upload, atau salah path), kode di atas **tidak memblokir** print — dia cuma `console.error` dan lanjut ke mode default QZ Tray (artinya popup Allow/Block akan muncul, tapi print tetap bisa jalan setelah user klik Allow)

### 5.5 Upgrade ke server-side signing (lebih aman, untuk skala lebih besar)

Kalau nanti web app ini dipakai banyak orang (bukan cuma personal), pola yang lebih aman:
- `private-key.pem` **tidak** ditaruh di public folder — simpan di server, di luar jangkauan akses langsung via URL
- Buat 2 endpoint backend: satu untuk mengembalikan isi certificate (`GET /qz-certificate`), satu untuk melakukan signing (`POST /qz-sign`, menerima string `toSign`, mengembalikan hasil signature memakai `private-key.pem` yang tersimpan di server)
- Di frontend, `setCertificatePromise` dan `setSignaturePromise` tinggal diarahkan `fetch()` ke dua endpoint itu, bukan langsung baca file `.pem`

---

## Langkah 6 — Kenapa domain online tetap bisa connect ke QZ Tray lokal

- Browser membuka web app di `https://example.com`
- JavaScript di halaman itu connect ke QZ Tray yang jalan di komputer yang sama, lewat `localhost:8181` (HTTP) atau `localhost:8182` (HTTPS/WSS)
- Domain web app dan lokasi QZ Tray **tidak perlu sama** — QZ Tray selalu diakses via `localhost`, bukan lewat domain publik manapun
- Kalau web app pakai HTTPS, browser modern **memblokir koneksi ke `ws://localhost` yang tidak terenkripsi** (mixed content) — wajib pakai `wss://localhost:8182`

---

## Langkah 7 — Trust sertifikat HTTPS localhost (kalau pakai WSS)

Kalau browser masih warning soal koneksi `localhost:8182` yang tidak dipercaya:

1. Buka QZ Tray dari system tray → **Advanced** → **Site Manager** atau **Certificate**
2. Cari file `root-ca.crt` yang di-generate otomatis saat install (biasanya di folder instalasi QZ Tray)
3. Install ke **Windows Certificate Store**: klik kanan file → **Install Certificate** → **Local Machine** → **Trusted Root Certification Authorities**
4. Restart browser

---

## Checklist akhir

- [ ] `java -version` menunjukkan AdoptOpenJDK 11 HotSpot
- [ ] Compile berhasil tanpa error JavaFX
- [ ] Installer custom (`qz-tray-community-2.1.1.exe`) berhasil dibuat & diinstall
- [ ] `private-key.pem` & `digital-certificate.txt` sudah diupload ke `public/qz-tray/`
- [ ] Library `jsrsasign` sudah di-load sebelum script signing
- [ ] Web app connect ke QZ Tray tanpa popup Allow/Block muncul
- [ ] Sertifikat `root-ca.crt` sudah di-trust di Windows (kalau pakai HTTPS)

---

## Troubleshooting umum


| Masalah | Penyebab | Solusi |
|---|---|---|
| `package javafx.embed.swing does not exist` | JDK tanpa JavaFX | Ganti ke AdoptOpenJDK 11 HotSpot |
| Popup masih muncul setelah compile | Certificate di frontend beda dengan yang di-embed saat compile | Pastikan `digital-certificate.txt` yang dipakai di `setCertificatePromise` sama persis dengan yang dipakai saat `ant nsis -Dauthcert.use=...` |
| Browser tetap warning saat HTTPS | `root-ca.crt` belum di-trust di Windows Certificate Store | Ulangi Langkah 6 |
| `git checkout tags/2.1.1` gagal (`fatal: not a commit`) | Tag di repo pakai prefix `v` | Pakai `git checkout tags/v2.1.1 -b build-2.1.1`, cek dulu dengan `git tag -l "v2.1*"` |
| `ant nsis -Dauthcert.use=...` gagal di akhir (`BUILD FAILED`, `Target "..." does not exist`) padahal exe sudah ke-generate | PowerShell salah parsing argumen `-D` tanpa quote | Bungkus dengan tanda kutip: `ant nsis "-Dauthcert.use=C:\qz-cert\digital-certificate.txt"` |
| `'ant' is not recognized` setelah setx | `setx` gagal diam-diam karena PATH sudah terlalu panjang | Set PATH via GUI (Environment Variables), bukan `setx`, lalu buka CMD baru |
| `'openssl' is not recognized` | OpenSSL belum di-set ke PATH | Tambahkan `C:\Program Files\Git\usr\bin` ke PATH via GUI — OpenSSL sudah bundled di Git for Windows |
