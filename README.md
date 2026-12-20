# Slide Presentasi Interaktif Praktikum Struktur Data 2026

Koleksi web slide presentasi praktikum mata kuliah **Praktikum Struktur Data** edisi 2026 di Laboratorium Ilmu Komputer Universitas Pertamina.

Presentasi dibangun menggunakan teknologi *single-page HTML mandiri (zero build-step)* dengan Tailwind CSS, GSAP 3.x animation engine, tipografi proyektor, serta dukungan tema gelap & terang.

---

## 🌐 Akses Langsung (GitHub Pages)

🔗 **[Buka Portal Utama](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/)**

| Modul | Topik Materi | Tautan Slide |
| :---: | :--- | :--- |
| **03** | ADT List Representasi Array Statis (Dale 2016, 9 Operasi, Biaya O(N)) | [Buka Slide Modul 3](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_modul3_2026_asd.html) |
| **04** | Singly Linked List (Stack vs Heap, Pointer Head, Allocation Balance) | [Buka Slide Modul 4](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_modul4_2026_asd.html) |
| **05** | Varian Linked List: Doubly & Circular (Invarian `p->next->prev==p`, Loop `do-while`) | [Buka Slide Modul 5](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_w5_varian_linked_list.html) |
| **06** | ADT Stack & Queue (LIFO, FIFO, Array Melingkar Modulo, Tail pada Queue) | [Buka Slide Modul 6](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_w6_stack_queue.html) |
| **09 (W10)** | ADT Set & Operasi Himpunan (Sorted Linked List, Two-Pointer, Sanity Check Data) | [Buka Slide Modul 9 (Pekan 10)](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_w10_adt_set.html) |
| **10 (W11)** | Pohon Biner dan Penelusurannya (Preorder/Inorder/Postorder, Level-Order Antrean Array, `dariArray`) | [Buka Slide Modul 10 (Pekan 11)](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_w11_pohon_biner.html) |
| **11 (W12)** | Binary Tree dan Binary Search Tree (Traversal Rekursif, `fromArray`, Delete Predecessor, `isBST`, `perintah.cpp`) | [Buka Slide Modul 11 (Pekan 12)](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_w12_bst.html) |
| **12 (W13)** | Heap dan Priority Queue (Complete Tree Array, `reheapUp`/`reheapDown`, `buildHeap`, `heapSort`, Boarding Queue, `kLargest`) | [Buka Slide Modul 12 (Pekan 13)](https://irfanwk.github.io/Praktikum-ASD-Slides-2026/slide_w13_heap_pq.html) |

---

## ⌨️ Pintasan Keyboard Navigasi Slide

- `←` / `Backspace` / `PageUp` : Slide sebelumnya
- `→` / `Space` / `PageDown` : Slide berikutnya
- `M` : Buka Table of Contents (Daftar Slide)
- `T` : Toggle Tema Gelap / Terang (Dark / Light)
- `F` : Toggle Layar Penuh (Fullscreen)
- `Home` / `End` : Lompat ke slide awal / akhir

---

## 💻 Standar Kompilasi C++ Laboratorium

Kode solusi acuan praktikum diuji menggunakan standar:
```bash
g++ -std=c++17 -Wall -Wextra -pedantic file.cpp -o file
```
Pengujian kebocoran memori (memory leak) dilakukan melalui teknik penghitungan **Allocation Balance** (`operator new` vs `operator delete`).
