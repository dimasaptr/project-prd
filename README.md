# AI Project Base (`project-prd`)

Kerangka dokumentasi modular untuk membangun dan memelihara aplikasi bersama agen AI agar **mudah di-*maintain***, **hemat token**, dan **minim halusinasi**.

> [!IMPORTANT]
> Jangan menyuapi `docs/01-PRD.md` secara berulang saat *coding* rutin. Untuk tugas implementasi dan *bugfix*, cukup berikan `AGENTS.md`, `docs/STATE.md`, dan bagian relevan dari `docs/02-ARCH.md`.

## Alur Kerja

```mermaid
flowchart LR
    A[AGENTS.md<br/>Aturan AI] --> B[01-PRD.md<br/>Batasan Produk]
    B --> C[02-ARCH.md<br/>Stack & Skema]
    C --> D[STATE.md<br/>Eksekusi & Sync]
    D -->|Loop per sesi| D
```

## Struktur & Peran Dokumen

| File | Sifat | Fungsi Utama | Kapan Diberikan ke AI? |
| :--- | :--- | :--- | :--- |
| [`AGENTS.md`](./AGENTS.md) | Statis | Aturan *coding*, batas ~200 baris/file, larangan *library* tanpa izin, sikap kritis. | Selalu aktif di setiap sesi. |
| [`docs/00-WORKFLOW.md`](./docs/00-WORKFLOW.md) | Panduan | Urutan eksekusi proyek baru & *prompt* interogasi terbalik. | Saat inisialisasi proyek baru. |
| [`docs/01-PRD.md`](./docs/01-PRD.md) | Statis per versi | Masalah, *In/Out of Scope*, *user flow*, *acceptance criteria*, *edge cases*. | Hanya saat merancang/revisi fitur. |
| [`docs/02-ARCH.md`](./docs/02-ARCH.md) | Semi-statis | *Tech stack* terkunci, struktur folder, skema data, pola *error/loading*. | Saat *setup* awal & perubahan skema. |
| [`docs/STATE.md`](./docs/STATE.md) | Dinamis | Progres terakhir, tugas mikro aktif, *known bugs*, dan *decision log*. | Awal dan akhir setiap sesi kerja. |

## Cara Menggunakan Template Ini

<details>
<summary><strong>Klik untuk melihat langkah inisialisasi proyek baru</strong></summary>

1. Buat repositori baru dari template ini (atau salin seluruh isi foldernya).
2. Buka [`docs/00-WORKFLOW.md`](./docs/00-WORKFLOW.md) dan jalankan *Prompt Interogasi Terbalik* dengan 1 paragraf ide mentah.
3. Isi [`docs/01-PRD.md`](./docs/01-PRD.md) hanya berdasarkan hasil jawaban final.
4. Kunci *tech stack* dan struktur data di [`docs/02-ARCH.md`](./docs/02-ARCH.md).
5. Pecah fitur menjadi tugas mikro di [`docs/STATE.md`](./docs/STATE.md), lalu mulai eksekusi per sesi.
6. Ganti isi `README.md` ini dengan dokumentasi spesifik aplikasimu.

</details>
