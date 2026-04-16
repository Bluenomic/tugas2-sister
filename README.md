# Simulasi Sistem Terdistribusi

Aplikasi ini adalah simulasi interaktif untuk memvisualisasikan dua model komunikasi utama dalam sistem terdistribusi: **Request-Response** dan **Publish-Subscribe**, menggunakan skenario dunia nyata untuk memberikan pemahaman yang lebih mendalam.

## Skenario Simulasi
1.  **Request-Response (Steam Game Search):**
    *   **Client (Steam App):** Mengirim query pencarian game.
    *   **Server (Steam DB):** Mencari di database dan mengirimkan daftar game yang cocok.
    *   **Karakteristik:** Sinkron, blocking (aplikasi menunggu data), dan tightly coupled.
2.  **Publish-Subscribe (YouTube Notification):**
    *   **Publisher (Content Creator):** Mengunggah video dan mempublikasikan notifikasi ke channel mereka.
    *   **Broker (YouTube Server):** Mengatur distribusi notifikasi ke seluruh penonton yang melakukan subscribe.
    *   **Subscriber (User/Penonton):** Menerima notifikasi di perangkat mereka jika melakukan subscribe ke channel terkait.
    *   **Karakteristik:** Asinkron, decoupled, dan scalable.

## Logika Simulasi
- **Latensi Jaringan:** Menggunakan fungsi `delay()` dengan `Math.random()` untuk mensimulasikan *network jitter* dan waktu pemrosesan server yang bervariasi antara 400ms hingga 1500ms.
- **Pengukuran Performa:** Menggunakan `performance.now()` untuk menghitung latensi *round-trip* pada model Request-Response secara akurat.
- **Visualisasi Aliran Data:** Menggunakan CSS Animations untuk menunjukkan pergerakan paket data secara fisik antar entitas dalam sistem.

## Interpretasi Hasil
- **Average Latency (RR):** Menunjukkan waktu rata-rata yang dibutuhkan dari pengiriman permintaan hingga balasan diterima. Latensi tinggi mensimulasikan beban server yang berat atau gangguan jaringan.
- **Delivery Ratio (PS):** Dalam Pub-Sub, satu pesan dari Publisher bisa menghasilkan banyak pesan yang diterima oleh Subscriber, menunjukkan efisiensi model ini dalam distribusi data massal.

## Cara Penggunaan

### Prasyarat
Pastikan Anda telah menginstal [Node.js](https://nodejs.org/).

### Instalasi & Menjalankan
```bash
# 1. Masuk ke direktori
cd tugas2-sister

# 2. Instal dependensi
npm install

# 3. Jalankan aplikasi
npm run dev
```
Buka browser di `http://localhost:5173`.

---
*Tugas 2 - Sistem Paralel dan Terdistribusi*    
Nama: Imam Dzulvan Muffid    
NIM: 11231031