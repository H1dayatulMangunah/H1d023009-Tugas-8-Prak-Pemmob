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
Tugas ini merupakan implementasi **CRUD Produk** menggunakan Flutter.  
Aplikasi dibuat berdasarkan modul praktikum Pemrograman Mobile Pertemuan 10, dengan tambahan syarat:

- Setiap AppBar diberi nama panggilan **"Una"**  
- Membuat halaman Login, Registrasi, List Produk, Detail Produk, dan Form Tambah/Ubah Produk  
- Menggunakan data statis (belum terhubung API) sesuai modul  
- Menyertakan **screenshots** dan **penjelasan kode setiap halaman**

---

# 🧩 1. Halaman Login (`login_page.dart`)

![Screenshot Login Una](assets/Login-Screenshot%202025-11-24.png)

### **Penjelasan**
- Menggunakan `StatefulWidget` karena ada validasi form.
- Input terdiri dari:
  - Email → `TextFormField` dengan validasi tidak boleh kosong.
  - Password → `TextFormField` dengan `obscureText: true`.
- Tombol **Login** menjalankan validasi melalui `_formKey.currentState!.validate()`.
- AppBar menggunakan judul **“Login Una”**.

---

# 🧩 2. Halaman Registrasi (`registrasi_page.dart`)

![Screenshot Registrasi Una](assets/Registrasi-Screenshot%202025-11-24.png)

### **Penjelasan**
- Terdiri dari empat input:
  - Nama
  - Email (dengan regex validasi format)
  - Password
  - Konfirmasi password (harus sama dengan password)
- Menggunakan `Form` + `_formKey` untuk validasi.
- Tombol **Registrasi** hanya menampilkan validasi (UI-only).
- AppBar berjudul **“Registrasi Una”**.

---

# 🧩 3. Halaman List Produk (`produk_page.dart`)

![Screenshot List Produk Una](assets/List-Screenshot%202025-11-24.png)

### **Penjelasan**
- Menampilkan daftar produk menggunakan:
  ```dart
  ListView(
    children: [
      ItemProduk(produk: Produk(...)),
      ...
    ]
  )
