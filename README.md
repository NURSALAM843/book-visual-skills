# Book Visual Skills (28 Agent Skills)

Kumpulan **28 Agent Skills** untuk mengubah foto sampul buku, halaman buku, atau catatan belajar menjadi **poster infografis 2D ukuran Instagram (`4:5`) + caption otomatis siap salin** tanpa teks tambahan.

Kompatibel dengan **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, **Codex**, dan agent lain yang mendukung standar terbuka `SKILL.md`.

## Prasyarat

- **Node.js 22+** (untuk menjalankan perintah `npx skills`)
- Agent yang digunakan memiliki akses alat pembuatan gambar (*image generation* bawaan atau melalui MCP)

## Cara Install (via npm / npx)

### 1. Install Semua Skill (Interaktif)

```bash
npx skills add NURSALAM843/book-visual-skills
```

### 2. Install Khusus untuk Agent Tertentu

- **Google Antigravity (proyek saat ini):**
  ```bash
  npx skills add NURSALAM843/book-visual-skills -a antigravity
  ```
- **Google Antigravity (global, aktif di semua proyek):**
  ```bash
  npx skills add NURSALAM843/book-visual-skills -a antigravity --global
  ```
- **Antigravity + Gemini CLI sekaligus:**
  ```bash
  npx skills add NURSALAM843/book-visual-skills -a antigravity -a gemini-cli
  ```
- **Claude Code / Cursor:**
  ```bash
  npx skills add NURSALAM843/book-visual-skills -a claude-code -a cursor
  ```

### 3. Install Satu Skill Tertentu Saja

```bash
npx skills add NURSALAM843/book-visual-skills --skill book-mindmap
```

### 4. Lihat Daftar Skill Sebelum Install

```bash
npx skills add NURSALAM843/book-visual-skills --list
```

### 5. Cek & Perbarui Skill ke Versi Terbaru

```bash
npx skills check
npx skills add NURSALAM843/book-visual-skills
```

> **Catatan Antigravity:** Setelah install, buka percakapan baru (atau jalankan `/skills reload` di CLI). Untuk sesi *remote* Antigravity, Anda juga dapat mengunggah folder skill melalui menu **Customizations > Skills**.

## Cara Penggunaan

Cukup unggah **foto sampul buku** atau **foto halaman buku/catatan**, lalu ketik perintah singkat dengan kode trigger-nya:

- *"Buatkan `/mindmap` dari buku ini"*
- *"`/iceberg` dari sampul buku ini"*
- *"`/analogy` dari halaman ini"*

Output otomatis berupa **gambar infografis 2D (`4:5`)** diikuti langsung oleh **caption Instagram siap salin**.

## Daftar 28 Skill

| No | Nama Skill | Trigger | Output 2D |
| --- | --- | --- | --- |
| 1 | `book-mindmap` | `/mindmap` | Poster infografis 2D Mind Map bercabang |
| 2 | `book-summary` | `/summary` | Poster infografis 2D Summary satu halaman |
| 3 | `book-simple` | `/simple` | Poster 2D cerita sederhana 3 panel komik edukasi |
| 4 | `book-explain` | `/explain` | Poster 2D Explainer mendalam |
| 5 | `book-example` | `/example` | Poster 2D berisi 6 contoh penerapan nyata sehari-hari |
| 6 | `book-analogy` | `/analogy` | Poster 2D Analogi artistik |
| 7 | `book-steps` | `/steps` | Poster 2D panduan langkah demi langkah |
| 8 | `book-flashcard` | `/flashcards` | Poster 2D Flashcards tanya-jawab modern |
| 9 | `book-quiz` | `/quiz` | Poster 2D Kuis pilihan ganda interaktif (kunci di caption) |
| 10 | `book-questions` | `/questions` | Poster 2D berisi 6 pertanyaan besar mendalam |
| 11 | `book-compare` | `/compare` | Poster 2D perbandingan berdampingan (*side-by-side*) |
| 12 | `book-review` | `/review` | Poster 2D Review & Bedah Komponen |
| 13 | `book-cheatsheet` | `cheatsheet` | Infografis cheatsheet bergaya viral Instagram |
| 14 | `book-iceberg-chart` | `/iceberg` | Infografis Iceberg Chart sinematik |
| 15 | `book-timeline` | `/timeline` | Infografis Timeline kronologis modern |
| 16 | `book-blueprint` | `/blueprint` | Poster 2D Technical Blueprint berlabel |
| 17 | `book-roadmap` | `/roadmap` | Poster 2D Roadmap perjalanan bertahap |
| 18 | `book-handwritten` | `/handwritten` | Gambar catatan tulis tangan estetik di buku spiral |
| 19 | `book-decision-matrix` | `/decision-matrix` | Poster 2D Decision Matrix berbobot skor |
| 20 | `book-flowchart` | `/flowchart` | Poster 2D Flowchart (diagram alir) |
| 21 | `book-infographic` | `/infographic` | Poster 2D Data Infographic berangka besar |
| 22 | `book-canvas` | `/canvas` | Poster 2D Canvas satu halaman |
| 23 | `book-layers` | `/layers` | Poster 2D Layers (irisan lapisan dari permukaan hingga inti) |
| 24 | `book-cycle` | `/cycle` | Poster 2D Cycle (diagram siklus melingkar) |
| 25 | `book-diagram` | `/diagram` | Poster ilustrasi 2D Diagram berlabel lengkap |
| 26 | `book-sketchnotes` | `/sketchnotes` | Poster 2D Sketchnotes bergaya doodle |
| 27 | `book-exploded-view` | `/exploded-view` | Poster 2D Exploded View komponen terurai melayang |
| 28 | `book-tree` | `/tree` | Poster 2D Tree Diagram (diagram pohon bercabang) |

## Lisensi

MIT
