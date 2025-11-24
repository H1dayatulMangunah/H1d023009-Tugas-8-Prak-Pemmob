# Tugas 8 – Pertemuan 10  
## Aplikasi CRUD Produk – Tokokita (Versi Una)

---

# 👤 Identitas  
**Nama:** Hidayatul Mangunah  
**NIM:** H1D023009  
**Shift KRS:** F  
**Shift Baru:** E  

---

# 📌 Deskripsi Singkat  
Tugas ini merupakan implementasi **CRUD Produk** menggunakan Flutter berdasarkan modul Tokokita, dengan ketentuan khusus:

- Setiap AppBar wajib menggunakan nama panggilan **"Una"**
- Membuat halaman Login, Registrasi, List Produk, Detail Produk, Tambah Produk, dan Ubah Produk
- Menggunakan data statis (tanpa backend)
- Menyertakan screenshot dan penjelasan kode pada setiap halaman aplikasi

---

# 🧩 1. Halaman Login (`login_page.dart`)

![Screenshot Login Una](assets/Login-Screenshot%202025-11-24.png)

### Penjelasan
- Menggunakan `StatefulWidget` untuk validasi form.
- Terdapat 2 input:
  - **Email** (`TextFormField`) → wajib diisi
  - **Password** (`TextFormField`) → disembunyikan dengan `obscureText`
- Tombol **Login** akan memanggil `validate()` dari `_formKey`.
- AppBar menggunakan judul **"Login Una"**.

---

# 🧩 2. Halaman Registrasi (`registrasi_page.dart`)

![Screenshot Registrasi Una](assets/Registrasi-Screenshot%202025-11-24.png)

### Penjelasan
- Input yang tersedia:
  - Nama
  - Email (regex validasi format)
  - Password
  - Konfirmasi password
- Semua input divalidasi dengan `Form` + `_formKey`.
- AppBar: **"Registrasi Una"**

---

# 🧩 3. Halaman List Produk (`produk_page.dart`)

![Screenshot List Produk Una](assets/List-Screenshot%202025-11-24.png)

### Penjelasan
- Menampilkan daftar produk menggunakan `ListView`.
- Setiap item menggunakan widget `ItemProduk`.
- Saat item ditekan → membuka halaman **Detail Produk**.
- AppBar berjudul **"List Produk Una"**.
- Ada tombol `+` untuk menambah produk.
- Menu `Logout` tersedia di Drawer.

---

# 🧩 4. Halaman Tambah Produk & Ubah Produk (`produk_form.dart`)

### 🟦 Tampilan Tambah Produk  
![Tambah Produk](assets/Tambah-Screenshot%202025-11-24.png)

### 🟧 Tampilan Ubah Produk  
![Ubah Produk](assets/Ubah-Screenshot%202025-11-24.png)

### Penjelasan
- Satu halaman digunakan untuk:
  - **Tambah Produk** → AppBar: *TAMBAH PRODUK UNA*
  - **Ubah Produk** → AppBar: *UBAH PRODUK UNA*
- Field yang diisi:
  - Kode Produk
  - Nama Produk
  - Harga Produk
- Tombol simpan/ubah tampil sesuai modul:
  - Bentuk kotak
  - Warna abu-abu
  - Teks hitam

---

# 🧩 5. Halaman Detail Produk (`produk_detail.dart`)

![Detail Produk](assets/Detail-Screenshot%202025-11-24.png)

### Penjelasan
- Menampilkan detail:
  - Kode Produk
  - Nama Produk
  - Harga Produk
- Tombol:
  - **EDIT** (warna hijau) → membuka form edit
  - **DELETE** (warna merah) → memunculkan dialog konfirmasi
- Layout, jarak komponen, dan warna tombol dibuat **sama dengan modul**.

