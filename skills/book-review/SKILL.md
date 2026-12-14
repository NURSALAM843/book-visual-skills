---
name: book-review
description: Ubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D Review & Bedah Komponen ukuran Instagram (4:5) dan caption otomatis. Gunakan skill ini ketika pengguna menyebut /review, review, ulasan buku, atau bedah isi.
---
# Book Review

Skill untuk mengubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D Review & Bedah Komponen ukuran Instagram (4:5) yang padat informasi dan estetik beserta caption otomatis.

## When to Use

- Pengguna mengunggah foto sampul buku, halaman buku, atau menyebutkan topik dan mengetik /review, review, ulasan buku, atau bedah isi.

## Steps

1. **Ekstraksi Materi Menyeluruh:** Identifikasi isi utama dari foto sampul buku (atau ekstrak lengkap dari halaman buku/catatan) tanpa memangkas fakta penting.
2. **Generate Gambar 2D Instagram (4:5):** Gunakan alat pembuatan gambar dengan rasio aspek 4:5 (kecuali pengguna meminta rasio lain). Sertakan foto sampul sebagai referensi gambar jika pengguna mengunggah sampul buku, dan tuliskan seluruh teks judul, poin, label, serta intisari secara eksplisit di prompt.
   - **Struktur & Gaya Visual:** Bedah buku/materi menjadi 6 blok review bernomor (Ide Utama, Gaya Bahasa, Kelebihan, Catatan Kritis, Nilai Praktis, Cocok untuk Siapa) plus kotak KESIMPULAN AKHIR di bawah. Gaya visual: grid 2x3 kartu review berilustrasi spot 2D artistik.
   - **Bahasa Teks di Gambar:** Bahasa Indonesia (atau ikuti bahasa permintaan pengguna).
3. **Buat Caption Instagram Otomatis:** Tulis caption siap salin berisi hook pembuka, ringkasan nilai utama/pelengkap dari buku, CTA (save/share/komentar), dan 5-8 hashtag relevan.
4. **Format Output Minimalis:** Tampilkan **HANYA** gambar hasil generate diikuti langsung oleh caption Instagram.

## Gotchas

- Jangan menambahkan teks pembuka, penutup, atau tabel Markdown terpisah di luar caption.
