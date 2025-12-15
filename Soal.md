# UTS PRAKTIKUM – MANAJEMEN JARINGAN

## Project: Docker – ZeroTier – Git

UTS ini berbentuk **1 project praktikum** yang mengintegrasikan **Git, Docker, Caddy, MySQL, phpMyAdmin, dan ZeroTier**.

Mahasiswa **WAJIB** mengikuti seluruh ketentuan di bawah ini. Penyimpangan dari ketentuan akan berdampak pada pengurangan nilai atau nilai 0.

---

## 1. Repository Git

* **Nama Repository (WAJIB)**:

  ```
  {nim}-udb-uts
  ```
* **Visibility**: `PUBLIC`
* **Branch utama**: `main`
* Seluruh pengerjaan dilakukan di branch `main`
* Repository **tidak boleh di-rename**
* Contoh nama repository. NIM = 240104001 , 240104001-udb-uts

---

## 2. Struktur Repository (WAJIB)

```
uts-docker-zerotier-nginx/
├── docker-compose.yml
├── caddy/
│   └── Caddyfile
└── README.md
```

---

## 3. Container & Service Name (WAJIB)

| Service    | Nama Container   |
| ---------- | ---------------- |
| MySQL      | `uts_mysql`      |
| phpMyAdmin | `uts_phpmyadmin` |
| Caddy      | `uts_caddy`      |

Nama container **tidak boleh diubah**

---

## 4. MySQL & phpMyAdmin Credential

Gunakan credential berikut **TANPA MODIFIKASI**:

### MySQL

```
Database  : uts_db
Username  : uts_user
Password  : uts_password
Root Pass : root_uts
```

### phpMyAdmin

Login menggunakan:

```
Server   : uts_mysql
Username : uts_user
Password : uts_password
```

---

## 5. Docker Network & IP Address

* Gunakan **1 custom bridge network**
* **Nama network**:

  ```
  uts_internal_net
  ```

### Subnet (WAJIB)

```
172.28.NIM.0/24
```

Contoh:

* NIM: `240104001`
* Gunakan 2 digit terakhir. Jika 01 berarti 1, jika 10 berarti 10.
* Subnet: `172.28.1.0/24`

### Static IP (WAJIB)

| Container  | IP Address      |
| ---------- | --------------- |
| MySQL      | `172.28.NIM.10` |
| phpMyAdmin | `172.28.NIM.20` |
| Caddy      | `172.28.NIM.30` |

---

## 6. Port & Akses Keamanan

### ❌ DILARANG ❌

* Expose port MySQL ke `0.0.0.0`
* Mengakses phpMyAdmin secara langsung dari host

### ✅ DIPERBOLEHKAN

* MySQL hanya dapat diakses:

  * Dari container Docker
  * Dari IP **ZeroTier host**
* phpMyAdmin hanya dapat diakses melalui **Caddy (Reverse Proxy)**

---

## 7. Custom Port HTTP Caddy (WAJIB & UNIK)

Gunakan format:

```
8 + 2 digit terakhir NIM
```

Contoh:

| NIM     | Port HTTP |
| ------- | --------- |
| 2211045 | 8045      |
| 2311099 | 8099      |

Docker Compose:

```yaml
ports:
  - "PORT_NIM:80"
```

---

## 8. Custom Port MySQL (WAJIB & UNIK)

Gunakan format:

```
33 + 2 digit terakhir NIM
```

Contoh:

| NIM     | Port MySQL |
| ------- | ---------- |
| 2211045 | 3345       |
| 2311099 | 3399       |

Bind **HANYA ke IP ZeroTier host**:

```yaml
ports:
  - "IP_ZEROTIER:PORT_MYSQL:3306"
```

---

## 9. ZeroTier (WAJIB & PUBLIC)

* ZeroTier **dijalankan di HOST (bukan container)**
* Cantumkan ID Network Zerotier kalian pada link pengumpulan tugas

❌ Tidak mencantumkan informasi ZeroTier → **nilai ZeroTier = 0**

---

## 10. Akses Service

### phpMyAdmin (via Caddy)

```
http://IP_HOST:PORT_HTTP
```

### MySQL via ZeroTier

```
mysql -h IP_ZEROTIER -P PORT_MYSQL -u uts_user -p
```

---

## 11. Dokumentasi Wajib

README ini **WAJIB** berisi:

1. Nama & NIM mahasiswa
2. Port HTTP dan Port MySQL yang digunakan
3. IP ZeroTier
4. Langkah menjalankan project
5. Screenshot:

   * `docker ps`
   * Akses phpMyAdmin melalui Caddy
   * Koneksi MySQL melalui ZeroTier

---

## 12. Sanksi

| Pelanggaran                | Konsekuensi        |
| -------------------------- | ------------------ |
| Repository private         | Nilai 0            |
| Port default               | -5                |
| Nama container salah       | -5                |
| Postgresql expose publik   |-15            |
| ZeroTier tidak dicantumkan | -10 |

---

## Catatan

* Project ini **wajib dikerjakan secara individu**
* Seluruh konfigurasi dapat diverifikasi
* Plagiarisme **Nilai 0**

---

**SELAMAT MENGERJAKAN – KERJAKAN DENGAN JUJUR & TELITI**
