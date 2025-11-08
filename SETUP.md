# Aplikasi Pemesanan Restoran - Setup Guide

## Konfigurasi Firebase

1. Buka file `app.html` dan cari bagian Firebase Configuration (baris ~70)
2. Ganti nilai-nilai berikut dengan konfigurasi Firebase project Anda:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_STORAGE_BUCKET",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

## Setup Firestore Collections

### 1. Koleksi `menu`
Buat koleksi dengan nama `menu` di Firestore. Setiap dokumen harus memiliki struktur:

```javascript
{
    name: "Nasi Goreng",
    price: 25000,
    description: "Nasi goreng spesial dengan telur dan ayam",
    image: "https://example.com/image.jpg", // optional
    category: "Makanan" // contoh: "Makanan", "Minuman", "Camilan"
}
```

**Contoh data menu:**
- Nasi Goreng (Rp 25.000)
- Mie Ayam (Rp 20.000)
- Gado-gado (Rp 15.000)
- Es Teh Manis (Rp 5.000)
- Es Jeruk (Rp 6.000)

### 2. Koleksi `orders`
Koleksi ini akan dibuat otomatis saat customer melakukan pesanan. Struktur data:

```javascript
{
    tableNumber: 12, // number
    items: [
        {
            id: "menu_item_id",
            name: "Nasi Goreng",
            price: 25000,
            quantity: 2
        }
    ],
    totalPrice: 50000, // number
    status: "pending", // atau "paid"
    timestamp: Timestamp,
    paidAt: Timestamp // hanya jika status = "paid"
}
```

## Rules Firestore (Security Rules)

Tambahkan rules berikut di Firebase Console > Firestore > Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Menu - read only untuk semua
    match /menu/{menuId} {
      allow read: if true;
      allow write: if false; // Hanya admin yang bisa menulis
    }
    
    // Orders - bisa create dan update sendiri
    match /orders/{orderId} {
      allow create: if true;
      allow read: if true;
      allow update: if true;
      allow delete: if false;
    }
  }
}
```

## Cara Menggunakan

### Untuk Demo Cepat:
1. Buka `app.html` di browser dengan URL: `app.html?meja=12`
2. Jika menu masih kosong, akan muncul tombol **"Tambah Menu Contoh"**
3. Klik tombol tersebut untuk menambahkan 10 menu contoh secara otomatis
4. Setelah itu, aplikasi siap digunakan untuk demo!

### Mengelola Menu (Admin):
1. Buka `admin.html` di browser
2. Gunakan tombol **"Tambah Menu Contoh"** untuk menambahkan 10 menu contoh sekaligus
3. Atau gunakan form untuk menambahkan menu satu per satu
4. Anda juga bisa menghapus menu yang tidak diperlukan

### Untuk Customer:
1. Buka `app.html` di browser
2. Akses dengan URL: `app.html?meja=12` (ganti 12 dengan nomor meja)
3. Customer dapat:
   - Melihat menu
   - Menambahkan item ke keranjang
   - Mengubah jumlah item
   - Melakukan pesanan dan pembayaran

## Testing

Untuk testing, Anda bisa:
1. Menambahkan beberapa item menu di Firestore
2. Membuka `app.html?meja=1` di browser
3. Menambahkan item ke keranjang
4. Melakukan pesanan
5. Klik "Saya Sudah Bayar"
6. Cek di Firestore console bahwa status order berubah menjadi "paid"

## Catatan

- Pastikan Firebase project sudah dibuat dan Firestore sudah diaktifkan
- Pastikan rules Firestore sudah dikonfigurasi dengan benar
- Aplikasi ini menggunakan Firebase SDK versi 10.7.1 (compat mode)
- TailwindCSS di-load via CDN untuk kemudahan penggunaan
