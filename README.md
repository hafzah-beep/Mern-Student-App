# MERN Student App

## Deskripsi Proyek

MERN Student App adalah aplikasi sederhana berbasis MERN Stack (MongoDB, Express.js, React.js, dan Node.js) yang digunakan untuk mengelola data mahasiswa.

Aplikasi ini memungkinkan pengguna untuk:

* Menambahkan data mahasiswa
* Menyimpan data ke MongoDB
* Mengambil data dari database
* Menampilkan daftar mahasiswa pada antarmuka React

Proyek ini dibuat untuk memenuhi tugas praktikum MERN Stack dan integrasi frontend-backend menggunakan REST API.

---

## Teknologi yang Digunakan

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* CORS
* Dotenv

### Frontend

* React.js
* Axios

---

## Struktur Proyek

```text
mern-student-app
│
├── backend
│   ├── models
│   │   └── Student.js
│   ├── .env
│   ├── package.json
│   └── server.js
│
└── frontend
    ├── src
    │   ├── App.js
    │   ├── App.css
    │   └── index.js
    ├── public
    └── package.json
```

---

## Instalasi Backend

Masuk ke folder backend:

```bash
cd backend
```

Install dependency:

```bash
npm install
```

Buat file `.env`

```env
MONGO_URI=mongodb://127.0.0.1:27017/studentdb
PORT=5000
```

Jalankan server:

```bash
node server.js
```

Output yang diharapkan:

```text
MongoDB Connected
Server Running on Port 5000
```

---

## Instalasi Frontend

Masuk ke folder frontend:

```bash
cd frontend
```

Install dependency:

```bash
npm install
```

Jalankan aplikasi React:

```bash
npm start
```

Aplikasi akan berjalan pada:

```text
http://localhost:3000
```

---

## API Endpoint

### Menambah Data Mahasiswa

**POST**

```http
http://localhost:5000/students
```

Body:

```json
{
  "name": "Hafiza",
  "course": "React JS"
}
```

Response:

```json
{
  "success": true,
  "message": "Student Saved"
}
```

---

### Mengambil Data Mahasiswa

**GET**

```http
http://localhost:5000/students
```

Response:

```json
[
  {
    "_id": "...",
    "name": "Hafiza",
    "course": "React JS"
  }
]
```

---

## Fitur

* Menambahkan data mahasiswa
* Menyimpan data ke MongoDB
* Menampilkan daftar mahasiswa
* Integrasi React dengan Express API
* Penggunaan Mongoose Schema
* Penggunaan React Hooks (useState dan useEffect)

---

## Pengujian End-to-End

1. Jalankan MongoDB.
2. Jalankan backend pada port 5000.
3. Jalankan frontend pada port 3000.
4. Masukkan data mahasiswa pada form.
5. Klik tombol Simpan.
6. Data dikirim ke Express API.
7. Data disimpan ke MongoDB.
8. Frontend mengambil data menggunakan API GET.
9. Data ditampilkan pada halaman aplikasi.

---

## Hasil

Aplikasi berhasil mengimplementasikan:

* Express Server
* MongoDB Connection
* Mongoose Schema
* REST API (GET dan POST)
* React Form
* Axios Request
* Data Fetching dengan useEffect
* Tampilan Data menggunakan map()

---

## Author

Hafizatun Hasanah

STMIK Kaputama Binjai
