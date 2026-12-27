# STANDAR VERSIONING, CHANGELOG, DAN PENCATATAN PERUBAHAN

> **Status: PROPOSED** — usulan WS07, belum berlaku sebelum ditinjau MCR dan disetujui Project Owner.

- **Tujuan:** memberi cara konsisten untuk memberi versi dan mencatat perubahan dokumen.
- **Versi:** v1.1
- **Tanggal:** 2026-12-27
- **DRI:** AI Specialist Workstream 07
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner
- **Path aktual:** `docs/08-standar-versioning-changelog-dan-pencatatan-perubahan-PROPOSED.md`
- **Rujukan:** `docs/00-OPERATING-CHARTER.md`, `docs/02-REPOSITORY-STRUCTURE.md`, `docs/04-ROADMAP-AND-STATUS.md`, `docs/06-sop-dokumentasi-dan-knowledge-management.md`, `templates/DECISION-LOG-TEMPLATE.md`.

## 1. Tujuan dan prinsip
Changelog menjelaskan perubahan dengan bahasa manusia. Git History menyimpan rekaman teknis perubahan dan commit. Commit atau nomor versi tidak otomatis berarti dokumen disetujui. Keputusan Project Owner yang disetujui dan dicatat tetap menjadi acuan.

## 2. Status aturan
Penggunaan Git History dan larangan mengarang commit/ID mengikuti dokumen fondasi. Format changelog, aturan nomor versi, pola pesan commit, dan frekuensi review di dokumen ini masih **USULAN** sampai disetujui Project Owner.

## 3. Nomor versi
Format usulan: `vMAJOR.MINOR`.
- `v1.0`: draf awal.
- `v1.1`: perbaikan tanpa mengubah aturan inti.
- `v2.0`: perubahan besar pada tujuan, aturan inti, struktur, atau kewenangan.

Revisi isi yang diajukan menaikkan versi. Koreksi ejaan/format yang tidak mengubah makna dapat dicatat melalui commit tanpa menaikkan versi. Revisi dokumen APPROVED diajukan sebagai PROPOSED; aturan lama tetap berlaku sampai revisi disetujui. Nomor versi tidak menjadikan isi dokumen berlaku.

## 4. Format changelog
Letakkan `## Riwayat Perubahan` di akhir dokumen berversi.

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | YYYY-MM-DD | Draf awal. | PROPOSED |
| v1.1 | YYYY-MM-DD | Ringkasan perubahan. | PROPOSED |

Catat hanya versi yang benar-benar diserahkan. Jangan menulis bahwa perubahan masuk GitHub sebelum commit diverifikasi.

## 5. Changelog dan Git History
Contoh: changelog menyebut `v1.1 — memperjelas aturan handover`; Git History menunjukkan commit yang benar-benar menyimpan perubahan tersebut. Jangan menulis SHA atau tautan commit yang belum diperiksa.

## 6. Pesan commit yang disarankan
Pola: `jenis: ringkasan perubahan`. Contoh:
- `docs: add documentation SOP`
- `docs: revise knowledge base index`
- `docs: update project handover`
- `fix: correct broken documentation links`

Pesan commit menjelaskan perubahan tersimpan, bukan persetujuan dokumen.

## 7. Keputusan dan ID
Gunakan `templates/DECISION-LOG-TEMPLATE.md`. Jangan membuat ID sembarangan. Mekanisme alokasi `DOC-XXX` dan prosedur ID baru dalam SOP WS07 masih usulan sampai disetujui Project Owner. Jika belum ada ID resmi, tandai sementara dan minta MCR menentukan langkah berikutnya.

## 8. Prosedur perubahan
1. Buka file terbaru pada branch yang benar.
2. Periksa status dan versi.
3. Tentukan jenis perubahan.
4. Minta persetujuan bila menyentuh aturan, ruang lingkup, biaya, keamanan, atau kewenangan.
5. Edit file yang sama kecuali ada keputusan membuat file baru.
6. Perbarui versi dan changelog bila revisi isi.
7. Periksa Preview di GitHub mobile.
8. Commit dengan pesan jelas.
9. Buka kembali file untuk verifikasi.
10. Perbarui roadmap/handover jika status atau keputusan berubah.

## 9. Larangan
- Jangan memakai nama file `final`, `final-baru`, `fix2`, atau `terbaru`.
- Jangan menghapus versi lama yang tersimpan di Git History.
- Jangan menyatakan APPROVED hanya karena file di-commit.
- Jangan menulis changelog untuk perubahan yang belum terjadi.
- Jangan mengarang ID atau commit SHA.
- Jangan mengubah dokumen fondasi tanpa izin.

## 10. Checklist
- [ ] File terbaru dan branch benar.
- [ ] Nama file/path benar.
- [ ] Versi dan changelog akurat.
- [ ] Status tidak dinaikkan tanpa persetujuan.
- [ ] Tidak ada ID atau SHA palsu.
- [ ] Preview diperiksa di HP.
- [ ] Pesan commit jelas.
- [ ] Setelah commit, file dibuka ulang.
- [ ] Tautan dari dokumen lain masih benar.

## 11. Batasan dan pengujian
Belum diuji melalui simulasi multi-AI, konflik edit bersamaan, atau pemulihan backup. Mekanisme ID manual tidak menjamin bebas tabrakan. Pengujian diperlukan sebelum standar disetujui.

## Riwayat Perubahan
| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Draf awal. | PROPOSED |
| v1.1 | 2026-12-27 | Koreksi metadata Path agar sama dengan nama file aktual GitHub. | PROPOSED |
