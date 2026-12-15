# Architecture: [Nama Proyek]

## 1. Tech Stack (Locked)
- **Runtime / Bahasa:** [Contoh: TypeScript 5.x]
- **Framework:** [Nama + Versi]
- **Styling / UI:** [Nama + Versi]
- **Database / Storage:** [Nama + Versi]
- **External API / Services:** [Daftar jika ada, atau tulis "Tidak ada"]

## 2. Struktur Folder

    src/
    ├── components/   # Komponen UI murni tanpa logika bisnis berat
    ├── features/     # Modul fitur terisolasi (opsional untuk proyek menengah)
    ├── services/     # Logika bisnis, pemanggilan API, akses data
    ├── types/        # Definisi tipe data, interface, dan skema
    └── utils/        # Fungsi pembantu murni (pure functions)

## 3. Skema Data & Kontrak API (Data-First)
### Entitas Utama
- `[NamaEntitas]`: `{ id: string, ... }`

### Endpoint / Kontrak Data
- `[METHOD / Fungsi]`: Input `{ ... }` -> Output `{ ... }`

## 4. Pola Standar Error, Loading & Empty State
- **Loading:** [Contoh: Gunakan komponen Spinner atau skeleton standar]
- **Error:** [Contoh: Format `{ code, message }` dan tampilkan via satu komponen alert/toast baku]
- **Empty State:** [Contoh: Teks instruksi singkat + 1 tombol aksi utama]
