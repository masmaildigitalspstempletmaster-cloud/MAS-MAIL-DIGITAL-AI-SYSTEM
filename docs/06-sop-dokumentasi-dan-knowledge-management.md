# SOP Dokumentasi & Knowledge Management

- **Status:** PROPOSED
- **Versi:** v1.0
- **Tanggal:** 2026-12-27
- **DRI:** AI Specialist Workstream 07
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner
- **Path usulan:** `docs/06-sop-dokumentasi-dan-knowledge-management.md`
- **Sumber:** `docs/00`–`05`, `templates/`, prompt WS07
- **Commit sumber:** `1b2c2f5`
- **Dependensi:** review MCR; backup kedua (roadmap OPEN-05)

## 1. Tujuan dan lingkup

Menetapkan cara menulis, menyimpan, memperbarui, dan mengarsipkan dokumen proyek. Berlaku untuk Workstream 01–12, manusia maupun AI.

SOP ini tidak menggantikan dokumen fondasi. Jika bertentangan, dokumen fondasi berlaku dan konflik dilaporkan ke MCR.

## 2. Sumber kebenaran

Ikuti urutan pada `docs/00-OPERATING-CHARTER.md` bagian 5.

Aturan tambahan: **satu informasi, satu tempat**. Dokumen lain cukup menautkan, tidak menyalin.

## 3. Metadata wajib

Setiap dokumen substansial memuat di bagian atas:

- Judul dan tujuan
- DRI (satu pemilik)
- Versi dan tanggal (`YYYY-MM-DD`)
- Status
- Sumber dan dependensi
- Path file

Template kosong dan file catatan pendek boleh tanpa metadata lengkap.

## 4. Status

Tiga jenis status tidak boleh dicampur.

**Status dokumen**

- `DRAFT`: sedang ditulis.
- `PROPOSED`: diajukan untuk review.
- `REVIEWED`: sudah diperiksa MCR, belum disetujui.
- `APPROVED`: disetujui Project Owner dan tercatat.
- `REVISION REQUIRED`: harus diperbaiki.
- `SUPERSEDED`: diganti dokumen lain; cantumkan penggantinya.

**Status pekerjaan:** ikuti `docs/04-ROADMAP-AND-STATUS.md` bagian 9.

**Status keputusan:** ikuti `templates/DECISION-LOG-TEMPLATE.md` (Proposed, Accepted, Rejected, Superseded).

AI Specialist hanya boleh menetapkan `DRAFT` atau `PROPOSED`.

## 5. Aturan penulisan

- Markdown dengan heading `#`, `##`, `###` berurutan.
- Paragraf pendek, satu gagasan per paragraf.
- Tabel paling banyak 4 kolom dan wajib punya baris pemisah `|---|`. Jika lebih, pakai daftar.
- Path dan nama file ditulis sebagai `kode`.
- Pisahkan dengan label: **Fakta**, **Asumsi**, **Pertanyaan terbuka**, **Rekomendasi**, **Keputusan**.
- Sebelum commit, buka **Preview** untuk memeriksa tampilan.

## 6. Penamaan dan penempatan

Lokasi folder mengikuti `docs/02-REPOSITORY-STRUCTURE.md`.

- File baru: huruf kecil dan tanda hubung.
- File lama: jangan diganti nama tanpa memperbarui semua tautan.
- Dilarang: `final`, `baru`, `fix2` pada nama file.
- Folder opsional dibuat saat file pertamanya tersedia.

## 7. ID

- Keputusan: `DEC-001`, `DEC-002`, dan seterusnya.
- Perubahan: `CHG-001`, `CHG-002`, dan seterusnya.
- Isu terbuka: `OPEN-01`, melanjutkan penomoran roadmap.

ID tidak pernah dipakai ulang.

## 8. Versioning

- `v1.0`: versi pertama yang diajukan.
- `v1.1`: perbaikan atau tambahan tanpa mengubah aturan inti.
- `v2.0`: mengubah aturan, struktur, atau kewenangan.
- Salah ketik atau format: cukup commit, versi tetap.

Perubahan isi pada dokumen `APPROVED` membuat versi baru berstatus `PROPOSED`. Versi yang disetujui tetap ada di riwayat Git; catat commit-nya.

## 9. Changelog dan keputusan

Setiap dokumen berversi diakhiri riwayat singkat:

- `CHG-001` | 2026-12-27 | v1.0 | Draf awal diajukan.

Keputusan penting dicatat dengan `templates/DECISION-LOG-TEMPLATE.md` dan disimpan di `docs/decisions/`, satu file per keputusan. Contoh nama: `dec-001-struktur-prompts.md`.

## 10. Kapan dokumen diperbarui

- Keputusan disetujui atau dibatalkan.
- Ruang lingkup, arsitektur, atau proses berubah.
- File dipindah atau diganti nama.
- Fase selesai atau pekerjaan berpindah AI.

Pembaruan dilakukan pada sesi yang sama. Satu file tidak diedit dua AI bersamaan.

## 11. Arsip

Jangan menghapus dokumen yang pernah `APPROVED`. Tandai `SUPERSEDED`, tulis penggantinya, dan biarkan di path semula.

## 12. Handover

Ikuti `docs/03-QUALITY-GATES-AND-HANDOVER.md` bagian 3. Tambahkan commit terakhir yang dibaca dan tanggal pemeriksaan.

## 13. Keamanan

- Jangan menulis password, API key, token, data pribadi, atau rahasia bisnis.
- Pakai placeholder, misalnya `<NAMA_ENV_VAR>`.
- Jika rahasia terlanjur terunggah, segera cabut atau ganti, lalu lapor ke MCR.

## 14. Menyimpan lewat HP Android

Gunakan browser di github.com. Nama menu dapat berubah.

1. Buka repository, pilih branch `main`.
2. File baru: masuk folder tujuan, **Add file** > **Create new file**.
3. File lama: buka file, ketuk ikon pensil.
4. Tempel isi, periksa **Preview**.
5. **Commit changes**, tulis pesan, misalnya `docs: tambah sop dokumentasi ws07`.
6. Buka ulang file untuk memastikan isi dan path benar.

## 15. Checklist sebelum mengajukan

- [ ] Metadata lengkap.
- [ ] Status sesuai kewenangan.
- [ ] Tidak menduplikasi dokumen lain.
- [ ] Path dan tautan sudah diperiksa.
- [ ] Nyaman dibaca di layar HP.
- [ ] Tidak ada data rahasia.
- [ ] Changelog diperbarui.
- [ ] Klaim yang belum terbukti ditandai `BELUM DIVERIFIKASI`.

## Riwayat perubahan

- `CHG-001` | 2026-12-27 | v1.0 | Draf awal diajukan sebagai `PROPOSED`.
