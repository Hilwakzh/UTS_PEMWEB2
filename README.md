# Task Manager API

## Deskripsi

Backend sederhana untuk aplikasi Task Manager menggunakan Node.js, Express, dan PostgreSQL. API ini digunakan untuk mengelola data tugas (task) seperti menambah, melihat, mengupdate, dan menghapus data.

## Fitur

* CRUD Task
* Koneksi PostgreSQL (pg)
* Middleware logging
* Validasi input (title wajib)
* Error handling (404 jika data tidak ditemukan)
* Nodemon untuk auto-restart server

## Endpoint

* GET /tasks → Ambil semua task
* GET /tasks/:id → Ambil task berdasarkan ID
* POST /tasks → Tambah task
* PUT /tasks/:id → Update task
* DELETE /tasks/:id → Hapus task

## Cara Menjalankan

```bash
npm install
npm run dev
```

Server berjalan di:

```
http://localhost:3000
```

## Catatan

Pastikan PostgreSQL aktif dan database sudah dibuat.
screenshot get, put, getby1, post dan delete :
<img width="1486" height="1010" alt="Screenshot 2026-04-25 193454" src="https://github.com/user-attachments/assets/fcd5cf12-0852-470d-bcdb-b4fff07d1cf1" />
<img width="1488" height="1010" alt="Screenshot 2026-04-25 193510" src="https://github.com/user-attachments/assets/a7cf3fb2-8912-4a39-ab31-39595f7cfc1c" />
<img width="1486" height="1014" alt="Screenshot 2026-04-25 193527" src="https://github.com/user-attachments/assets/cc7d6311-79cb-4716-94a3-798f2c6190b0" />
<img width="1490" height="1011" alt="Screenshot 2026-04-25 193547" src="https://github.com/user-attachments/assets/b0683c01-9152-444d-a071-c6b608519f54" />
<img width="1489" height="1018" alt="Screenshot 2026-04-25 193600" src="https://github.com/user-attachments/assets/3baeec09-ede3-4d12-8022-ff9ae1209a29" />
