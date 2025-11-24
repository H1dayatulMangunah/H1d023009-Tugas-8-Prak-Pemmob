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

Ketentuan khusus:
- Setiap AppBar wajib menggunakan nama panggilan **"Una"**
- Halaman yang dibuat:
  - Login  
  - Registrasi  
  - List Produk  
  - Detail Produk  
  - Tambah Produk  
  - Ubah Produk  
  - Delete Produk (UI only)
- Menggunakan data statis (tanpa backend API)
- Dokumentasi berisi **screenshots + penjelasan**

---

# 🧩 1. Halaman Login (`login_page.dart`)
### Penjelasan
- Menggunakan `StatefulWidget` untuk validasi form.
- Terdapat 2 input:
  - **Email** (`TextFormField`) → wajib diisi
  - **Password** (`TextFormField`) → disembunyikan dengan `obscureText`
- Tombol **Login** akan memanggil `validate()` dari `_formKey`.
- AppBar menggunakan judul **"Login Una"**.

⚠️ **Catatan:**  
Tampilan Login belum ditampilkan karena modul selanjutnya akan menghubungkannya dengan API.

---

# 🧩 2. Halaman Registrasi (`registrasi_page.dart`)

### Penjelasan
- Input yang tersedia:
  - Nama
  - Email (regex validasi format)
  - Password
  - Konfirmasi password
- Semua input divalidasi dengan `Form` + `_formKey`.
- AppBar: **"Registrasi Una"**

⚠️ **Catatan:**  
Tampilan Registrasi juga belum ditampilkan karena akan dikonfigurasi menggunakan API.

---


# 🧩 3. Halaman List Produk (`produk_page.dart`)

![Screenshot List Produk Una](assets/List-Screenshot%202025-11-24%20211237.png)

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
![Tambah Produk](assets/Tambah-Screenshot%202025-11-24%20211252.png)

### 🟧 Tampilan Ubah Produk  
![Ubah Produk](assets/Ubah-Screenshot%202025-11-24%20211320.png )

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

![Detail Produk](assets/Detail-Screenshot%202025-11-24%20211305.png)

### Penjelasan
- Menampilkan detail:
  - Kode Produk
  - Nama Produk
  - Harga Produk
- Tombol:
  - **EDIT** (warna hijau) → membuka form edit
  - **DELETE** (warna merah) → memunculkan dialog konfirmasi
- Layout dibuat mengikuti modul:
  - Jarak antar widget  
  - Warna tombol  
  - Bentuk kotak 

# 🧩 6. Tampilan Delete Produk (Konfirmasi Hapus)

![Delete Produk](assets/Delete-Screenshot%202025-11-24%20211330.png)

### Penjelasan  
- Ketika tombol **DELETE** ditekan, muncul dialog konfirmasi (`AlertDialog`).
- Terdapat dua opsi:
  - **Ya** → kembali ke List Produk  
  - **Batal** → menutup dialog  
- Fitur delete masih UI-only (belum menghapus data secara real karena belum menggunakan database/API).

---

# 🧩 7. Halaman Logout (Drawer)

![Logout](assets/Logout-Screenshot%202025-11-24%20211346.png)

### Penjelasan  
- Menu Logout berada pada Drawer sebelah kiri halaman List Produk.  
- Saat menu Logout ditekan:
  - Aplikasi akan melakukan `Navigator.pushReplacement()` untuk kembali ke halaman **Login Una**.
  - Tidak menyisakan halaman sebelumnya di stack.
- Fitur Logout masih UI-only karena autentikasi belum dikoneksikan dengan API.
- Logout dirancang sesuai modul: sederhana, langsung kembali ke layar Login.
