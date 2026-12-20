# AGENTS.md — Workspace Guidelines for Asprak ASD

Repositori ini adalah ruang kerja Asisten Praktikum untuk mata kuliah **Praktikum Struktur Data (ASD)** di Laboratorium Ilmu Komputer Universitas Pertamina. Keluaran yang dipublikasikan ke repositori ini adalah portal web dan slide presentasi interaktif berbasis single-page HTML untuk GitHub Pages (`https://irfanwk.github.io/Praktikum-ASD-Slides-2026/`).

> **Portabilitas Lintas Perangkat:** Seluruh aturan pembuatan slide, penulisan, animasi, dan QA tercantum mandiri di dokumen ini agar langsung dapat dijalankan di perangkat mana pun dan oleh agen AI apa pun (Antigravity, Codex, Claude Code, Hermes, Cursor, dll.) tanpa bergantung pada skill lokal mesin tertentu. Jika skill `interactive-lab-slides` atau `humanizer` tersedia di lingkungan agen, muat juga sebagai referensi pelengkap.

---

## 1. Keamanan Repositori & Batasan Commit (Wajib Dipatuhi)

Repositori Git ini bersifat **publik** (untuk GitHub Pages). Agen dan kontributor **DILARANG** men-stage, meng-commit, atau men-push:
- Berkas kunci jawaban, kode solusi acuan, maupun test case rahasia (`*KUNCI*`, `*_solusi*`, `*rahasia*`).
- Berkas panduan asisten / asprak (`*Panduan*`, `*Asisten*`, `*Asprak*`).
- Dokumen modul asli maupun bahan ajar mentah mingguan (`*.pdf`, `*.doc`, `*.docx`, folder `w10/`, `w11/`, `w12/`, atau `w<angka>/` baru).
- Berkas internal agen dan skrip scratch (`.hermes/`, `*.py`, symlink lokal `agents.md`, binary `*.out`/`*.exe`/`*.o`).

**Berkas yang boleh di-track di Git:** `AGENTS.md`, `README.md`, `.gitignore`, `index.html`, dan `slide_*.html`.
Selalu verifikasi `git status` serta `git diff --cached --stat` sebelum menjalankan `git commit` dan `git push`.

---

## 2. Konteks Materi & Konvensi Berkas Workspace

### A. Portal & Slide Presentasi Web Aktif
Setiap slide dibangun sebagai **single-file HTML mandiri** (*zero build-step*) agar dapat dibuka langsung di browser offline maupun lewat GitHub Pages:
- `index.html`: Portal Hub interaktif berisi katalog kartu seluruh modul serta kontrol tema (`T`), layar penuh (`F`), dan pintasan angka modul. **Jangan pernah menimpa `index.html` dengan isi slide modul tunggal.**
- `slide_modul3_2026_asd.html`: **Modul 3** — ADT List Representasi Array Statis (Dale 2016, C++ prosedural tanpa `std::vector` / alokasi dinamis, 9 operasi, biaya $O(N)$).
- `slide_modul4_2026_asd.html`: **Modul 4** — Singly Linked List (`list_t` di Stack vs `node_t` di Heap, Allocation Balance, 8 operasi Dale).
- `slide_w5_varian_linked_list.html`: **Modul 5 (W5)** — Varian Linked List: Doubly & Circular (invarian `p->next->prev == p`, fungsi `utuh(L)`, loop `do-while` circular, dealokasi).
- `slide_w6_stack_queue.html`: **Modul 6 (W6)** — ADT Stack (LIFO) & ADT Queue (FIFO) pada Array Statis, Circular Array modulo, serta Linked List dengan Tail.
- `slide_w10_adt_set.html`: **Modul 9 (W10)** — ADT Set & Operasi Himpunan (Sorted Linked List, Two-Pointer, Sanity Check Data).
- `slide_w11_pohon_biner.html`: **Modul 10 (W11)** — Pohon Biner dan Penelusurannya (Preorder/Inorder/Postorder, Level-Order Antrean Array, `dariArray`).
- `slide_w12_bst.html`: **Modul 11 (W12)** — Binary Tree dan Binary Search Tree (Traversal Rekursif, `fromArray`, Delete Predecessor, `isBST`, `perintah.cpp`).
- `slide_w13_heap_pq.html`: **Modul 12 (W13)** — Heap dan Priority Queue (Complete Tree Array, `reheapUp`/`reheapDown`, `buildHeap`, `heapSort`, Boarding Queue, `kLargest`).

**Konvensi modul baru:** gunakan format nama `slide_w<pekan>_<topik_ringkas>.html`, lalu sinkronkan kartu tautan di `index.html` dan tabel di `README.md`.

### B. Sumber Materi Lokal (Diabaikan Git)
Dokumen modul PDF/DOCX, panduan asisten, berkas mahasiswa, dan berkas kunci praktikum diletakkan secara lokal (misal PDF edisi 2026 di root atau folder `w10/`, `w11/`, `w12/`, dst.) dan sudah dikecualikan oleh `.gitignore`.

### C. Standar Kompilasi C++ Laboratorium
Setiap contoh kode pada slide maupun pengujian kode solusi lokal (jangan di-commit) harus valid terhadap standar kompilasi resmi lab:
```bash
g++ -std=c++17 -Wall -Wextra -pedantic file.cpp -o file
```
Validasi kebocoran memori dilakukan dengan teknik **Allocation Balance** (kesetaraan jumlah `new` vs `delete`) atau menggunakan `-fsanitize=address` bila sistem mendukung.

---

## 3. Standar Pembuatan Slide Interaktif & Penulisan

### A. Alur Pedagogi & Jumlah Slide Dinamis
- **Hindari kuota slide kaku:** sesuaikan jumlah slide secara proporsional dengan kedalaman modul:
  - **Sesi teori/konsep:** umumnya 8–12 slide.
  - **Sesi lengkap (teori + bedah latihan/TODO):** umumnya 12–16 slide.
- **Alur ajar standar:** Cover → *The Why* & Aturan Lab → Mental Model & Analogi Fisik Konkret → Teori & Katalog Operasi → Simulator Interaktif → Analisis Biaya (*Cost Analysis*) & Kondisi Batas → (Opsional) Bedah Latihan & Checklist Uji.
- **Gaya bahasa (Humanizer):** gunakan istilah CS standar (dengan padanan/penjelasan bahasa Indonesia teknis yang lugas dan komunikatif). Hindari diksi AI dramatis berlebihan (misal *"hukum sakral"*, *"bencana petaka"*, *"bug yang langsung berteriak"*); gunakan penjelasan objektif (*"pelanggaran prasyarat"*, *"urutan penugasan pointer"*, *"overhead memori"*, *"dangling pointer"*).

### B. Arsitektur Frontend Single-File
- **Dependensi CDN:** Tailwind CSS CDN, GSAP 3.x CDN (`https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js`), serta Google Fonts (`Inter` dan `Fira Code`).
- **Tipografi Proyektor:** heading `text-3xl` s.d. `text-6xl`, teks isi `text-base` s.d. `text-xl`, kartu materi lega (`p-4` s.d. `p-6`) dengan kontras tinggi.
- **Pembangkitan Berkas Besar (>80 KB / >1500 baris):** rakit HTML via skrip Python sementara (jangan di-commit) agar tidak terpotong batas output. Saat menggabungkan bagian HTML, gunakan newline murni `"\n".join(...)` (bukan `"\\n".join(...)`) supaya tidak muncul teks literal `\n` di dalam DOM.
- **Navigasi Keyboard Wajib:**
  - `←` / `Backspace` / `PageUp`: Slide sebelumnya
  - `→` / `Space` / `PageDown`: Slide berikutnya
  - `M`: Buka/tutup modal Table of Contents
  - `T`: Toggle tema Gelap / Terang (Dark / Light)
  - `F`: Toggle Layar Penuh (Fullscreen)
  - `Home` / `End`: Lompat ke slide pertama / terakhir

### C. Simulator Animasi Fisik (GSAP 60 FPS)
- **Fungsi Deterministik Murni $f(p)$:** koordinat ($X, Y$), skala, opasitas, dan kurva SVG wajib dihitung murni sebagai fungsi dari progress $p \in [0, 1]$ agar 100% reversibel saat slider scrubber digeser bolak-balik.
- **Dilarang Mutasi State di Callback:** jangan memanggil `splice()` atau memodifikasi array sumber di dalam callback animasi agar node tidak terduplikasi saat scrubbing.
- **Kontrol & Boundary Cases:** durasi animasi default 1.8–2.2 detik, dilengkapi tombol kecepatan (`0.5x`, `1x`, `2x`), scrubber dua arah `0–100%`, serta tombol simulasi pelanggaran batas (*counter-example*, misalnya pop saat kosong, overflow array, atau dangling pointer).
- **Geometri SVG:** kabel dua arah dipisah ketinggiannya (misal $Y - 10$ dan $Y + 10$) dengan marker panah `orient="auto"` dan `refX` menempel presisi pada port node.

---

## 4. Alur Kerja Modul Baru & Protokol QA

1. **Analisis Materi Lokal:** ekstrak isi modul PDF/DOCX dan pahami tujuan, batasan bahasa (misal larangan STL), struktur data, operasi, serta kasus batasnya.
2. **Rancang & Bangun Slide:** ikuti standar pada Bagian 3, lalu perbarui tautan di `index.html` dan `README.md`.
3. **Verifikasi Lokal (Preview & QA Browser):**
   Jalankan server lokal sementara (`python3 -m http.server 8000`) lalu uji di browser / Playwright:
   - **Console & Runtime:** bebas `SyntaxError`, `TypeError`, dan `ReferenceError`; Tailwind dan GSAP termuat; fungsi navigasi bekerja.
   - **Clean DOM:** tidak ada stray text node literal (seperti `\n`) langsung di dalam `#slideContainer`.
   - **Kontras Tema Terang & Gelap:** di Light Mode, teks `<input>`, `<select>`, `<option>`, badge, dan kartu wajib kontras gelap di atas latar terang (tidak ada teks putih di atas latar terang).
   - **Scrubbing Stress Test:** geser slider scrubber bolak-balik minimal 10x antara 0% dan 100%; jumlah elemen harus tetap konsisten dan posisi 0% kembali bersih.
   - **Navigasi & Portal:** uji pintasan keyboard (`←`, `→`, `Space`, `M`, `T`, `F`) serta verifikasi seluruh tautan kartu dan tombol `T`/`F` di `index.html` valid tanpa 404.
4. **Commit & Push Bersih:** cek `git status` agar hanya file publik yang ikut ter-stage, lalu commit dan push ke `origin/main`.
