# Aplikasi Pemesanan Restoran - File Overview

## File yang Tersedia

### 1. `app.html` - Aplikasi Utama untuk Customer
File utama aplikasi pemesanan restoran. Fitur:
- ✅ Mobile-first design
- ✅ Deteksi nomor meja dari URL
- ✅ Menampilkan menu dari Firestore
- ✅ Keranjang belanja dengan fitur lengkap
- ✅ Proses pesan & bayar
- ✅ **Tombol "Tambah Menu Contoh"** jika menu kosong (untuk demo cepat)

**Cara pakai:** Buka `app.html?meja=12` di browser

### 2. `admin.html` - Panel Admin untuk Mengelola Menu
File untuk mengelola menu restoran. Fitur:
- ✅ Tambah menu contoh (10 menu sekaligus)
- ✅ Tambah menu baru satu per satu
- ✅ Lihat daftar semua menu
- ✅ Hapus menu

**Cara pakai:** Buka `admin.html` di browser

### 3. `SETUP.md` - Panduan Setup
Panduan lengkap untuk setup Firebase dan Firestore

## Menu Contoh yang Tersedia

Saat Anda klik "Tambah Menu Contoh", akan ditambahkan 10 menu berikut:

1. **Nasi Goreng Spesial** - Rp 25.000
2. **Mie Ayam Bakso** - Rp 20.000
3. **Gado-gado** - Rp 15.000
4. **Sate Ayam (10 tusuk)** - Rp 30.000
5. **Rendang** - Rp 35.000
6. **Es Teh Manis** - Rp 5.000
7. **Es Jeruk** - Rp 6.000
8. **Jus Alpukat** - Rp 12.000
9. **Capcay** - Rp 22.000
10. **Soto Ayam** - Rp 18.000

Semua menu sudah dilengkapi dengan gambar dari Unsplash dan deskripsi.

## Quick Start untuk Demo

1. **Setup Firebase** (lihat SETUP.md)
2. **Buka `admin.html`** dan klik "Tambah Menu Contoh"
3. **Buka `app.html?meja=1`** untuk melihat aplikasi customer
4. **Demo siap digunakan!**

## Catatan Penting

- Pastikan Firebase sudah dikonfigurasi di kedua file (`app.html` dan `admin.html`)
- Gunakan konfigurasi Firebase yang sama di kedua file
- Menu contoh menggunakan gambar dari Unsplash (gratis)
- Anda bisa mengubah atau menambah menu melalui `admin.html`

