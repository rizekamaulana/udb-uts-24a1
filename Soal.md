# UTS PRAKTIKUM – MANAJEMEN JARINGAN

## Project: Docker – ZeroTier – Git

UTS ini berbentuk **1 project praktikum** yang mengintegrasikan **Git, Docker, MySQL, PostgreSQL, Adminer, dan ZeroTier**.

Fokus utama UTS ini adalah **isolasi network Docker** dan **kontrol akses layanan database menggunakan ZeroTier**.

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
└── README.md
```

---

## 3. Container & Service Name (WAJIB)

| Service    | Nama Container |
| ---------- | -------------- |
| MySQL      | `uts_mysql`    |
| PostgreSQL | `uts_postgres` |
| Adminer    | `uts_adminer`  |

Nama container **tidak boleh diubah**

---

## 4. Database Credential (WAJIB)

Gunakan credential berikut **TANPA MODIFIKASI**.

### MySQL

```
Database  : uts_mysql_db
Username  : uts_user
Password  : uts_password
Root Pass : root_uts
```

### PostgreSQL

```
Database : uts_postgres_db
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
172.30.NIM.0/24
```

Contoh:

* NIM: `2211045`
* Gunakan 2 digit terakhir. Jika 01 berarti 1, jika 10 berarti 10.
* Subnet: `172.30.45.0/24`

### Static IP (WAJIB)

| Container  | IP Address      |
| ---------- | --------------- |
| MySQL      | `172.30.NIM.10` |
| PostgreSQL | `172.30.NIM.20` |
| Adminer    | `172.30.NIM.30` |

---

## 6. Aturan Akses & Keamanan

### ❌ DILARANG ❌

* Expose port **MySQL** ke host
* Expose port **PostgreSQL** ke host
* Mengakses Adminer melalui `localhost` atau IP Jaringan lokal milik host. Adminer hanya boleh diakses via IP Zerotier milik host.

### ✅ DIPERBOLEHKAN

* MySQL & PostgreSQL hanya dapat diakses:

  * Dari container Docker (Adminer)
* Adminer **hanya boleh diakses melalui jaringan ZeroTier**

---

## 7. Port Adminer (WAJIB & UNIK)

Adminer harus menggunakan port HTTP unik dengan format:

```
8 + 2 digit terakhir NIM
```

Contoh:

| NIM     | Port Adminer |
| ------- | ------------ |
| 2211045 | 8045         |
| 2311099 | 8099         |

Bind port **HANYA ke IP ZeroTier host**:

```yaml
ports:
  - "IP_ZEROTIER:PORT_ADMINER:8080"
```

Jika Adminer bisa diakses dari `localhost` maka akan ada **Pengurangan Nilai**

---

## 8. ZeroTier (WAJIB & PUBLIC)

* ZeroTier **dijalankan di HOST (bukan container)**
** Cantumkan ID Network Zerotier kalian pada link pengumpulan tugas

❌ Tidak mencantumkan informasi ZeroTier maka **nilai ZeroTier = 0**

---

## 9. Akses Service

### Adminer (via ZeroTier)

```
http://IP_ZEROTIER:PORT_ADMINER
```

### MySQL (internal)

* Host: `uts_mysql`
* Port: `3306`

### PostgreSQL (internal)

* Host: `uts_postgres`
* Port: `5432`

---

## 10. Dokumentasi Wajib

README ini **WAJIB** berisi:

1. Nama & NIM mahasiswa
2. Port Adminer yang digunakan
3. IP ZeroTier
4. Cara menjalankan project
5. Screenshot:

   * `docker ps`
   * Adminer diakses via IP ZeroTier
   * Login Adminer ke MySQL
   * Login Adminer ke PostgreSQL

---

## 11. Sanksi

| Pelanggaran                | Konsekuensi        |
| -------------------------- | ------------------ |
| Repository private         | Nilai 0            |
| Port default               | -5                |
| Nama container salah       | -5                |
| Postgresql expose publik   |-10            |
| MySQL expose publik   |-10            |
| ZeroTier tidak dicantumkan | -10 |

---

## Catatan

* Project ini **wajib dikerjakan secara individu**
* Seluruh konfigurasi dapat diverifikasi
* Plagiarisme **Nilai 0**

---

**SELAMAT MENGERJAKAN – FOKUS PADA KEAMANAN & ISOLASI NETWORK**
