# UTS PRAKTIKUM – MANAJEMEN JARINGAN

## Project: Docker – ZeroTier – Git

UTS ini berbentuk **1 project praktikum** yang mengintegrasikan **Git, Docker, Nginx, Postgresql, Adminer, dan ZeroTier**.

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
{nim}-udb-uts/
├── docker-compose.yml
├── nginx/
│   └── default.conf
└── README.md
```

---

## 3. Container & Service Name (WAJIB)

| Service    | Nama Container   |
| ---------- | ---------------- |
| Postgresql | `uts_postgresql` |
| Adminer    | `uts_adminer`    |
| Nginx      | `uts_nginx`      |

Nama container **tidak boleh diubah**

---

## 4. Postgresql & Adminer Credential

Gunakan credential berikut **TANPA MODIFIKASI**:

### Postgresql

```
Database  : uts_db
Username  : uts_user
Password  : uts_password
Root Pass : root_uts
```

### phpMyAdmin

Login menggunakan:

```
Server   : uts_postgresql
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
| Postgresql | `172.28.NIM.10` |
| Adminer    | `172.28.NIM.20` |
| Nginx      | `172.28.NIM.30` |

---

## 6. Port & Akses Keamanan

### ❌ DILARANG ❌

* Expose port Postgresql ke `0.0.0.0`
* Mengakses Adminer secara langsung dari host

### ✅ DIPERBOLEHKAN

* Postgresql hanya dapat diakses:

  * Dari container Docker
  * Dari IP **ZeroTier host**
* Adminer hanya dapat diakses melalui **Nginx**

---

## 7. Custom Port HTTP Nginx (WAJIB & UNIK)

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

## 8. Custom Port Postgresql (WAJIB & UNIK)

Gunakan format:

```
54 + 2 digit terakhir NIM
```

Contoh:

| NIM     | Port Postgresql |
| ------- | ---------- |
| 2211045 | 5445       |
| 2311099 | 5499       |

Bind **HANYA ke IP ZeroTier host**:

```yaml
ports:
  - "IP_ZEROTIER:PORT_POSTGRESQL:5432"
```

---

## 9. ZeroTier (WAJIB & PUBLIC)

* ZeroTier **dijalankan di HOST (bukan container)**
* Cantumkan ID Network Zerotier kalian pada link pengumpulan tugas

❌ Tidak mencantumkan informasi ZeroTier maka **nilai ZeroTier = 0**

---

## 10. Akses Service

### Adminer

```
http://IP_HOST:PORT_HTTP
```

### Postgresql via ZeroTier

```
psql -h IP_ZEROTIER -p PORT_POSTGRESQL -U uts_user
```

---

## 11. Dokumentasi Wajib

README ini **WAJIB** berisi:

1. Nama & NIM mahasiswa
2. Port HTTP dan Port Postgresql yang digunakan
3. IP ZeroTier
4. Langkah menjalankan project
5. Screenshot:

   * `docker ps`
   * Akses Adminer via browser
   * Koneksi Postgresql melalui ZeroTier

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
