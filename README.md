# 👨‍🍳 Restaurant Employee API

API untuk mengelola data pegawai restoran.

---

## Base URL

```
http://localhost:3000
```

---

## Endpoints

### 1. Get All Users
**GET** `/user`

Mengambil dan menampilkan seluruh daftar data pegawai restoran.

**Response:**
```json
[
  {
    "id": 1,
    "nama": "Budi Santoso",
    "jabatan": "Kasir",
    "gaji": 4000000
  }
]
```

---

### 2. Get User by ID
**GET** `/user/:id`

Mengambil detail data satu orang pegawai secara spesifik berdasarkan ID.

**Params:**
| Parameter | Tipe   | Keterangan       |
|-----------|--------|------------------|
| `id`      | number | ID pegawai       |

**Response:**
```json
{
  "id": 1,
  "nama": "Budi Santoso",
  "jabatan": "Kasir",
  "gaji": 4000000
}
```

---

### 3. Create User
**POST** `/user`

Menambahkan data akun pegawai baru ke dalam sistem database.

**Body (JSON):**
```json
{
  "nama": "Siti Rahayu",
  "jabatan": "Pelayan",
  "gaji": 3500000
}
```

**Response:**
```json
{
  "message": "Pegawai berhasil ditambahkan",
  "data": {
    "id": 2,
    "nama": "Siti Rahayu",
    "jabatan": "Pelayan",
    "gaji": 3500000
  }
}
```

---

### 4. Update User
**PUT** `/user/:id`

Memperbarui data pegawai (misalnya update jabatan atau gaji) berdasarkan ID.

**Params:**
| Parameter | Tipe   | Keterangan       |
|-----------|--------|------------------|
| `id`      | number | ID pegawai       |

**Body (JSON):**
```json
{
  "jabatan": "Supervisor",
  "gaji": 5000000
}
```

**Response:**
```json
{
  "message": "Data pegawai berhasil diperbarui"
}
```

---

### 5. Delete User
**DELETE** `/user/:id`

Menghapus data pegawai dari sistem berdasarkan ID.

**Params:**
| Parameter | Tipe   | Keterangan       |
|-----------|--------|------------------|
| `id`      | number | ID pegawai       |

**Response:**
```json
{
  "message": "Data pegawai berhasil dihapus"
}
```

---

## Ringkasan Endpoint

| Method   | Endpoint     | Keterangan                        |
|----------|--------------|-----------------------------------|
| GET      | /user        | Ambil semua data pegawai          |
| GET      | /user/:id    | Ambil data pegawai berdasarkan ID |
| POST     | /user        | Tambah pegawai baru               |
| PUT      | /user/:id    | Update data pegawai               |
| DELETE   | /user/:id    | Hapus data pegawai                |
