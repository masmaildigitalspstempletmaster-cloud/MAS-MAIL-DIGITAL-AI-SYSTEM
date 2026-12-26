# 03 — QUALITY GATES & HANDOVER

## 1. Gerbang kualitas
Sebuah fase hanya boleh maju jika bukti minimum tersedia.

| Fase | Bukti minimum |
|---|---|
| Intake/Planning | tujuan, pengguna, ruang lingkup, prioritas, risiko, definisi sukses |
| Requirement | kebutuhan terstruktur dan acceptance criteria yang dapat diuji |
| Architecture | diagram/alur, komponen, data, integrasi, keputusan teknologi, risiko |
| UX/UI | user flow, wireframe/desain, states, responsif, spesifikasi komponen |
| Development | kode tersimpan, perubahan terjelaskan, review dasar, tidak ada secret |
| QA | test cases, hasil uji, bug tercatat, regresi diperiksa |
| Security | threat/risk review, akses, secrets, validasi, dependency, data |
| Release | persetujuan, deployment plan, backup, rollback, smoke test |
| Maintenance | monitoring, owner, jadwal backup, prosedur insiden dan pemulihan |

## 2. Definition of Done
Tugas dianggap selesai jika:
- acceptance criteria terpenuhi;
- hasil telah diperiksa;
- bukti pengujian atau alasan belum dapat diuji tersedia;
- dokumentasi diperbarui;
- perubahan tersimpan di repository;
- risiko dan keterbatasan dicatat;
- handover tersedia jika ada pekerjaan lanjutan.

## 3. Prosedur pergantian AI
AI lama menyiapkan:
- tujuan proyek dan konteks singkat;
- status fase dan task;
- keputusan yang sudah disetujui;
- file penting dan path;
- hal yang belum selesai;
- risiko/dependensi;
- instruksi langkah berikutnya.

AI baru harus membaca repository dan handover, memverifikasi status terkini, lalu melanjutkan dari task terbuka. AI baru tidak boleh menganggap ringkasan percakapan menggantikan pemeriksaan repository.

## 4. Backup & recovery minimum
- Tentukan sumber utama dan salinan backup.
- Simpan salinan berkala di lokasi terpisah dari repository utama.
- Jangan menyimpan secrets di backup dokumen biasa.
- Dokumentasikan siapa yang dapat memulihkan.
- Uji pemulihan secara berkala; backup yang belum pernah diuji belum terbukti dapat dipulihkan.
- Catat tanggal, cakupan, lokasi, hasil uji restore, dan tindakan koreksi.

## 5. Incident / rollback
Saat terjadi kegagalan:
1. Hentikan perubahan yang memperbesar dampak.
2. Catat gejala, waktu, perubahan terakhir, dan pengguna terdampak.
3. Tentukan opsi rollback atau pemulihan.
4. Minta persetujuan untuk tindakan berisiko.
5. Pulihkan dan verifikasi fungsi penting.
6. Dokumentasikan akar masalah dan pencegahan.
