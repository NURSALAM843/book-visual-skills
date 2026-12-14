---
name: book-decision-matrix
description: Ubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D Decision Matrix berbobot skor ukuran Instagram (4:5) dan caption otomatis. Gunakan skill ini ketika pengguna menyebut /decision-matrix, decision matrix, atau matriks keputusan.
---
# Book Decision Matrix

Skill untuk mengubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D Decision Matrix berbobot skor ukuran Instagram (4:5) yang padat informasi dan estetik beserta caption otomatis.

## When to Use

- Pengguna mengunggah foto sampul buku, halaman buku, atau menyebutkan topik dan mengetik /decision-matrix, decision matrix, atau matriks keputusan.

## Steps

1. **Ekstraksi Materi Menyeluruh:** Identifikasi isi utama dari foto sampul buku (atau ekstrak lengkap dari halaman buku/catatan) tanpa memangkas fakta penting.
2. **Generate Gambar 2D Instagram (4:5):** Gunakan alat pembuatan gambar dengan rasio aspek 4:5 (kecuali pengguna meminta rasio lain). Sertakan foto sampul sebagai referensi gambar jika pengguna mengunggah sampul buku, dan tuliskan seluruh teks judul, poin, label, serta intisari secara eksplisit di prompt.
   - **Struktur & Gaya Visual:** Bandingkan 3 opsi pada 4-5 kriteria (skor 1/5 sampai 5/5), hitung Total Skor akurat, dan tampilkan Pilihan Terbaik + 3 alasan. Gaya visual: tabel rounded berkode warna skor (hijau/kuning/merah muda), baris Total Skor menonjol, dan kotak piala pemenang di bawah.
   - **Bahasa Teks di Gambar:** Bahasa Indonesia (atau ikuti bahasa permintaan pengguna).
3. **Buat Caption Instagram Otomatis:** Tulis caption siap salin berisi hook pembuka, ringkasan nilai utama/pelengkap dari buku, CTA (save/share/komentar), dan 5-8 hashtag relevan.
4. **Format Output Minimalis:** Tampilkan **HANYA** gambar hasil generate diikuti langsung oleh caption Instagram.

## Gotchas

- Jangan menambahkan teks pembuka, penutup, atau tabel Markdown terpisah di luar caption.
