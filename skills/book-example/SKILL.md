---
name: book-example
description: Ubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D berisi 6 contoh penerapan nyata sehari-hari ukuran Instagram (4:5) dan caption otomatis. Gunakan skill ini ketika pengguna menyebut /example, example, contoh nyata, atau contoh penerapan.
---
# Book Example

Skill untuk mengubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D berisi 6 contoh penerapan nyata sehari-hari ukuran Instagram (4:5) yang padat informasi dan estetik beserta caption otomatis.

## When to Use

- Pengguna mengunggah foto sampul buku, halaman buku, atau menyebutkan topik dan mengetik /example, example, contoh nyata, atau contoh penerapan.

## Steps

1. **Ekstraksi Materi Menyeluruh:** Identifikasi isi utama dari foto sampul buku (atau ekstrak lengkap dari halaman buku/catatan) tanpa memangkas fakta penting.
2. **Generate Gambar 2D Instagram (4:5):** Gunakan alat pembuatan gambar dengan rasio aspek 4:5 (kecuali pengguna meminta rasio lain). Sertakan foto sampul sebagai referensi gambar jika pengguna mengunggah sampul buku, dan tuliskan seluruh teks judul, poin, label, serta intisari secara eksplisit di prompt.
   - **Struktur & Gaya Visual:** Susun 6 konsep/prinsip utama lengkap dengan penjelasan 1 baris dan label Contoh: yang konkret, plus kesimpulan di bawah. Gaya visual: grid 2x3 berisi 6 kartu bernomor dengan ilustrasi spot 2D berwarna cerah.
   - **Bahasa Teks di Gambar:** Bahasa Indonesia (atau ikuti bahasa permintaan pengguna).
3. **Buat Caption Instagram Otomatis:** Tulis caption siap salin berisi hook pembuka, ringkasan nilai utama/pelengkap dari buku, CTA (save/share/komentar), dan 5-8 hashtag relevan.
4. **Format Output Minimalis:** Tampilkan **HANYA** gambar hasil generate diikuti langsung oleh caption Instagram.

## Gotchas

- Jangan menambahkan teks pembuka, penutup, atau tabel Markdown terpisah di luar caption.
