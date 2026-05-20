# Laporan Hasil Praktikum: Final Project Aplikasi Berbasis Container

## Identitas Mahasiswa

- **Nama:** Zidan Rifqi Setyawan
- **NIM:** 2415354085
- **Kelas/Rombel:** 4A TRPL
- **Tanggal Praktikum:** 20 Mei 2026

---

## Teknologi & Tools yang Digunakan

- **Sistem Operasi:** Windows 11
- **Containerization:** Docker & Docker Compose
- **Bahasa Pemrograman / Framework:** Node.js
- **Database:** MySQL
- **Tools Lain:** VS Code, Git, Thunder Client

---

## Langkah-Langkah Praktikum & Dokumentasi

### Langkah 1: Pengujian Docker Compose, Volume, Network, Container

Mengimplementasikan arsitektur multi-container yang terdiri dari service aplikasi (backend) dan database. Seluruh service dihubungkan menggunakan Docker Network dan volume untuk persistensi data.

```bash
# Menjalankan seluruh project menggunakan Docker Compose
docker compose up --build -d
```

**Dokumentasi/Screenshot:**
![Pengujian Docker Compose](img/screenshot-compose-up.png)

---

### Langkah 2: Pengujian Endpoint -> Request dan Response (Thunder Client)

Menguji REST API Node.js untuk fitur CRUD User untuk memastikan aplikasi dapat menerima request dan berinteraksi dengan database.

**Test POST (Menambah Data):**
![Pengujian POST](img/screenshot-post.png)

**Test GET (Membaca Data):**
![Pengujian GET](img/screenshot-get.png)

---

### Langkah 3: Pengujian Upload ke Docker Hub

Melakukan proses penamaan ulang (tagging) image dari hasil build Dockerfile dan mengunggahnya ke repository Docker Hub.

```bash
docker tag final-project-docker-2415354085-app arluxion/user-service:v1.0
docker push arluxion/user-service:v1.0
```

**Dokumentasi/Screenshot:**
![Proses Push Docker Hub](img/screenshot-push-hub.png)

---

### Langkah 4: Pengujian Konfigurasi Environment Variable

Memastikan konfigurasi database berjalan secara dinamis menggunakan environment variable yang dimuat dari file `.env`.

**Dokumentasi/Screenshot:**
![Pengujian Environment Variable](img/screenshot-env-config.png)

---

## Kesimpulan

Project aplikasi multi-container berhasil dijalankan tanpa error menggunakan perintah `docker compose up`. Seluruh service (Node.js dan MySQL) dapat saling terhubung dengan baik melalui Docker Network. Penggunaan environment variable mempermudah manajemen konfigurasi, dan proses deployment ke Docker Hub berjalan lancar berkat penggunaan Dockerfile yang telah dioptimasi.