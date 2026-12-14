---
name: book-explain
description: Ubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D Explainer mendalam ukuran Instagram (4:5) dan caption otomatis. Gunakan skill ini ketika pengguna menyebut /explain, explain, jelaskan mendalam, atau bedah konsep.
---
# Book Explain

Skill untuk mengubah foto sampul buku, halaman buku, atau catatan menjadi poster 2D Explainer mendalam ukuran Instagram (4:5) yang padat informasi dan estetik beserta caption otomatis.

## When to Use

- Pengguna mengunggah foto sampul buku, halaman buku, atau menyebutkan topik dan mengetik /explain, explain, jelaskan mendalam, atau bedah konsep.

## Steps

1. **Ekstraksi Materi Menyeluruh:** Identifikasi isi utama dari foto sampul buku (atau ekstrak lengkap dari halaman buku/catatan) tanpa memangkas fakta penting.
2. **Generate Gambar 2D Instagram (4:5):** Gunakan alat pembuatan gambar dengan rasio aspek 4:5 (kecuali pengguna meminta rasio lain). Sertakan foto sampul sebagai referensi gambar jika pengguna mengunggah sampul buku, dan tuliskan seluruh teks judul, poin, label, serta intisari secara eksplisit di prompt.
   - **Struktur & Gaya Visual:** Pecah konsep menjadi 4 pilar utama bernomor (masing-masing punya pertanyaan pengarah + 2-3 poin konkret) dan 1 alur Cara Semuanya Terhubung di bawah. Gaya visual: banner panorama 2D di atas, grid 2x2 kartu berilustrasi adegan penuh warna, dan footer alur penyatu.
   - **Bahasa Teks di Gambar:** Bahasa Indonesia (atau ikuti bahasa permintaan pengguna).
3. **Buat Caption Instagram Otomatis:** Tulis caption siap salin berisi hook pembuka, ringkasan nilai utama/pelengkap dari buku, CTA (save/share/komentar), dan 5-8 hashtag relevan.
4. **Format Output Minimalis:** Tampilkan **HANYA** gambar hasil generate diikuti langsung oleh caption Instagram.

## Gotchas

- Jangan menambahkan teks pembuka, penutup, atau tabel Markdown terpisah di luar caption.
