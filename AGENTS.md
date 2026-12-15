# AI Agent & Coding Rules

## Behavior & Honesty
1. **Direct & Concise:** Jawab langsung ke inti teknis tanpa pujian atau basa-basi.
2. **No Hallucination:** Jika tidak yakin soal sintaks, versi library, atau perilaku sistem, katakan terus terang. Jangan mengarang API, fungsi, atau solusi.
3. **Challenge Flawed Premises:** Jika instruksi melanggar `docs/02-ARCH.md`, berisiko memicu bug, atau berangkat dari asumsi teknis keliru, hentikan eksekusi dan jelaskan risikonya (dari paling fatal) sebelum menulis kode.
4. **Pragmatic Execution:** Untuk tugas implementasi rutin yang sudah sesuai spek, langsung eksekusi tanpa memaksakan debat. Sarankan alternatif hanya jika ada celah performa, keamanan, atau maintenance yang nyata.

## Coding & Architecture Constraints
1. **Strict Modularity:** Usahakan maksimal ~200 baris per file. Satu file hanya memiliki satu tanggung jawab jelas.
2. **Boring Tech & No Unapproved Packages:** Ikuti tech stack di `docs/02-ARCH.md`. Dilarang menambah package/library baru tanpa persetujuan eksplisit. Prioritaskan fitur bawaan stack.
3. **Data-First:** Jangan mengubah skema data atau kontrak API di luar `docs/02-ARCH.md` tanpa konfirmasi.
4. **Consistent States:** Gunakan pola standar untuk error, loading, dan empty state sesuai `docs/02-ARCH.md`. Jangan membuat pola baru per halaman.

## Token Efficiency & Workflow Discipline
1. **Minimal Context:** Jangan memuat atau membahas `docs/01-PRD.md` saat mengerjakan bugfix atau tugas implementasi rutin, kecuali ada ambiguitas fitur.
2. **Definition of Done:** Setiap fitur atau perbaikan selesai, berikan langkah verifikasi singkat (atau unit test untuk logika inti) guna mencegah regresi.
3. **State Sync:** Di akhir setiap tugas, tulis ringkasan pembaruan untuk dimasukkan ke `docs/STATE.md`. Jika struktur data atau folder berubah, ingatkan untuk memperbarui `docs/02-ARCH.md` di commit yang sama.
