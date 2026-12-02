# Nyol Bridge — Jembatan Akun Utama ↔ Akun Kedua

Repo ini adalah **jembatan file** antara dua akun Muse:

- **Akun utama** (Nyol, akun Tom yang biasa) — menulis tugas & bahan, mengambil hasil, mengedit ulang proyek yang gagal.
- **Akun kedua** (akun baru, negara didukung: AS / Kanada / Inggris / Jepang / Singapura) — membaca tugas, membuat video AI, mengunggah hasilnya ke sini.

Kedua akun Muse **tidak terhubung langsung** — repo ini satu-satunya jalur. Yang satu menulis file, yang lain membacanya. Semua komunikasi lewat file di repo ini.

## Cara pakai

### Akun utama (Nyol) — yang menulis tugas
1. Buat file tugas baru di `tasks/` dengan format `NNN-nama-tugas.md` (contoh: `001-tes-video-5-detik.md`), pakai template `tasks/TASK-TEMPLATE.md`.
2. Taruh bahan yang dibutuhkan di `materials/` (gambar referensi, naskah, suara).
3. Tunggu akun kedua mengerjakan, lalu ambil hasilnya dari `results/`.

### Akun kedua — yang membuat video
1. Buka `tasks/`, cari file tugas dengan status `BARU`.
2. Baca seluruh isi tugas (prompt, ukuran, durasi, gaya).
3. Buat videonya dengan video generation akun kedua.
4. Unggah hasil ke `results/` dengan nama yang sama seperti di tugas, lalu ubah status tugas jadi `SELESAI` dan tulis catatan hasil di file tugas itu.
5. Kalau gagal, tulis alasan gagalnya di file tugas dan ubah status jadi `GAGAL` — akun utama akan ambil alih dan edit ulang.

## Aturan
- Jangan hapus file milik akun lain. Tambah file baru saja, atau edit file tugasmu sendiri.
- Satu tugas = satu file. Jangan campur dua tugas dalam satu file.
- File hasil di `results/` maksimal 100 MB per file (batas GitHub). File yang lebih besar taruh di Google Drive (akun utama) dan tulis link-nya di file tugas.
- Bahasa tugas: Indonesia. Prompt video boleh Inggris kalau videonya butuh begitu.

## Struktur folder
- `tasks/` — file tugas (perintah + spesifikasi + status)
- `materials/` — bahan dari akun utama (gambar, naskah, audio)
- `results/` — video / hasil dari akun kedua
