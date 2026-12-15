# Project Workflow

## Urutan Eksekusi Proyek Baru
1. **PRD (`docs/01-PRD.md`):** Tulis ide mentah dalam 1 paragraf, jalankan *Prompt Interogasi Terbalik* di bawah pada AI chat perencanaan, lalu susun `01-PRD.md` hanya berdasarkan jawaban final.
2. **Architecture (`docs/02-ARCH.md`):** Berikan `01-PRD.md` ke AI untuk mengunci tech stack (beserta versi), struktur folder, skema data, dan pola error/loading.
3. **Task Breakdown (`docs/STATE.md`):** Pecah fitur *In Scope* menjadi tugas mikro yang bisa selesai dan diuji dalam satu sesi.
4. **Build & Maintenance Loop:**
   - Buka sesi baru dengan membaca `AGENTS.md`, `docs/STATE.md`, dan bagian relevan dari `docs/02-ARCH.md`.
   - Eksekusi 1 tugas mikro -> verifikasi -> perbarui `docs/STATE.md` -> commit.
   - Jangan menyuapi `01-PRD.md` secara berulang saat coding rutin.

## Prompt Interogasi Terbalik (Untuk Fase Perencanaan PRD)
Salin prompt berikut ke AI chat saat memulai proyek baru:

> Bertindaklah sebagai Product Manager dan Software Architect yang kritis, singkat, dan lugas. Jangan memuji ide saya atau langsung membuat PRD.
>
> Ide mentah saya: [TULIS 1 PARAGRAF IDE DI SINI]
>
> Tugas kamu sekarang:
> 1. Sebutkan kelemahan paling fatal hingga ringan dari ide ini.
> 2. Berikan minimal 1 argumen tandingan terhadap pendekatan saya.
> 3. Ajukan 8-10 pertanyaan tajam untuk mencari celah pada alur pengguna, batasan *Out of Scope*, skema data, dan *edge case*.
>
> Tunggu jawaban saya sebelum menyusun `01-PRD.md`.
