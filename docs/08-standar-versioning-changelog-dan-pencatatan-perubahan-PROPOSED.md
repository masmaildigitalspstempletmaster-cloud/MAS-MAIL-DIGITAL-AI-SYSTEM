# STANDAR VERSIONING, CHANGELOG, DAN PENCATATAN PERUBAHAN

> **Status: PROPOSED** — dokumen ini merupakan usulan untuk ditinjau MCR dan Project Owner. Tidak ada aturan baru yang berlaku sebelum disetujui secara eksplisit.

- **Tujuan:** memberi cara konsisten untuk memberi versi dan mencatat perubahan dokumen proyek.
- **Versi:** v1.0
- **Status:** PROPOSED
- **Tanggal dibuat:** 2026-12-27
- **Penanggung jawab (DRI):** AI Specialist Workstream 07
- **Workstream:** 07 — Documentation & Knowledge Management
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner
- **Path usulan:** `docs/08-standar-versioning-changelog-dan-pencatatan-perubahan.md`
- **Rujukan:** `docs/00-OPERATING-CHARTER.md`, `docs/02-REPOSITORY-STRUCTURE.md`, `docs/04-ROADMAP-AND-STATUS.md`, `docs/06-sop-dokumentasi-dan-knowledge-management.md`, `templates/DECISION-LOG-TEMPLATE.md`, prompt WS07.

---

## 1. Tujuan

Standar ini membantu tim mengetahui:
- dokumen mana yang sedang berlaku;
- apa yang berubah;
- kapan perubahan dibuat;
- siapa yang mengusulkan dan menyetujuinya;
- bagaimana melihat versi sebelumnya.

GitHub menjadi tempat utama untuk melihat riwayat perubahan. Changelog membantu manusia memahami perubahan tanpa harus membaca seluruh riwayat commit.

## 2. Prinsip yang sudah berlaku dan usulan

### Prinsip rujukan

- Riwayat Git digunakan untuk menelusuri perubahan file.
- Perubahan standar harus dijelaskan dan dapat ditelusuri.
- Keputusan Project Owner yang sudah disetujui dan dicatat menjadi acuan utama.

### Aturan yang masih diusulkan

- Format changelog di dokumen ini.
- Panduan pemilihan nomor versi pada bagian 3.
- Format pesan commit pada bagian 6.
- Frekuensi pemeriksaan changelog pada bagian 8.

Semua aturan usulan menunggu persetujuan Project Owner.

## 3. Aturan nomor versi

Gunakan nomor versi pada isi dokumen, bukan menambahkan nomor versi ke nama file.

Format: `vMAJOR.MINOR`

Contoh:
- `v1.0`: draf awal.
- `v1.1`: perbaikan atau penambahan yang tidak mengubah aturan inti.
- `v2.0`: perubahan besar pada tujuan, aturan inti, struktur, atau kewenangan.

Ketentuan usulan:
1. Sebelum ada versi yang disetujui, revisi tetap menggunakan `v1.x`.
2. Perubahan isi yang diajukan untuk persetujuan harus menaikkan nomor versi.
3. Perbaikan ejaan atau format yang tidak mengubah makna dapat dicatat melalui commit tanpa menaikkan versi.
4. Versi `APPROVED` tidak boleh diam-diam ditimpa sebagai aturan berlaku. Revisi diajukan sebagai `PROPOSED` sampai disetujui.
5. Nomor versi tidak otomatis membuat isi dokumen berlaku.

## 4. Format changelog

Letakkan bagian `## Riwayat Perubahan` di bagian akhir dokumen berversi.

Gunakan format:

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | YYYY-MM-DD | Draf awal dibuat. | PROPOSED |
| v1.1 | YYYY-MM-DD | Ringkasan perubahan dan alasan. | PROPOSED |

Pedoman:
- Satu baris untuk satu versi yang benar-benar diserahkan.
- Tulis perubahan yang penting bagi pembaca, bukan setiap koreksi tanda baca.
- Jangan menyatakan perubahan sudah masuk GitHub sebelum commit dapat diverifikasi.
- Bedakan status dokumen dari status pekerjaan pada roadmap.

## 5. Hubungan changelog dan Git History

Keduanya memiliki fungsi berbeda:

- **Changelog:** menjelaskan dengan bahasa sederhana apa yang berubah dan mengapa.
- **Git History:** menyimpan rekaman teknis perubahan file dan commit.

Contoh:
- Changelog menyebut `v1.2 — memperjelas aturan handover`.
- Git History menunjukkan commit yang benar-benar menyimpan perubahan tersebut.

Jangan menulis tautan atau ID commit yang belum diperiksa.

## 6. Pesan commit yang disarankan

Gunakan pola singkat:

`jenis: ringkasan perubahan`

Contoh:
- `docs: add documentation SOP`
- `docs: revise knowledge base index`
- `docs: update project handover`
- `fix: correct broken documentation links`

Pesan commit menjelaskan perubahan yang disimpan, bukan menyatakan bahwa dokumen telah disetujui.

## 7. Keputusan dan ID perubahan

- Gunakan `templates/DECISION-LOG-TEMPLATE.md` untuk mencatat keputusan.
- Jangan membuat ID keputusan, perubahan, atau dokumen secara sembarangan.
- Ikuti aturan ID yang sudah berlaku dari dokumen sumber.
- Mekanisme alokasi `DOC-XXX` dan prosedur ID baru dalam SOP WS07 masih berupa usulan sampai Project Owner menyetujuinya.
- Jika belum ada ID resmi, gunakan penanda sementara yang jelas dan minta MCR menentukan langkah berikutnya.

## 8. Prosedur setiap perubahan dokumen

1. Buka file terbaru dari branch yang benar.
2. Periksa status dan versi saat ini.
3. Tentukan apakah perubahan hanya koreksi kecil atau revisi isi.
4. Minta persetujuan jika perubahan menyentuh aturan, ruang lingkup, atau kewenangan.
5. Edit file yang sama kecuali ada keputusan untuk membuat file baru.
6. Perbarui nomor versi dan changelog jika perubahan merupakan revisi isi.
7. Periksa Preview di GitHub mobile.
8. Commit dengan pesan yang menjelaskan perubahan.
9. Buka kembali file dari GitHub untuk memastikan hasil tersimpan.
10. Catat status, bukti commit, risiko, dan pekerjaan lanjutan pada handover atau roadmap oleh pihak yang berwenang.

## 9. Larangan

- Jangan menggunakan nama file seperti `final`, `final-baru`, `fix2`, atau `terbaru`.
- Jangan menghapus versi lama yang sudah tercatat di Git History.
- Jangan mengklaim dokumen `APPROVED` hanya karena sudah di-commit.
- Jangan menulis changelog untuk perubahan yang belum terjadi.
- Jangan mengarang ID atau commit SHA.
- Jangan mengubah dokumen fondasi tanpa izin yang diwajibkan.

## 10. Checklist sebelum commit

- [ ] File yang diedit adalah versi terbaru.
- [ ] Nama file dan path benar.
- [ ] Nomor versi sesuai jenis perubahan.
- [ ] Changelog menjelaskan perubahan secara akurat.
- [ ] Status dokumen tidak dinaikkan tanpa persetujuan.
- [ ] Tidak ada ID atau commit palsu.
- [ ] Preview sudah diperiksa di HP.
- [ ] Pesan commit menjelaskan perubahan.
- [ ] Setelah commit, file dibuka kembali untuk verifikasi.

## 11. Checklist setelah perubahan

- [ ] GitHub menunjukkan isi terbaru.
- [ ] Commit dapat dibuka.
- [ ] Tautan dari dokumen lain masih benar.
- [ ] Roadmap atau handover diperbarui oleh pihak berwenang bila diperlukan.
- [ ] Risiko dan hal yang belum diuji dicatat.

## 12. Batasan dan hal yang belum diuji

Dokumen ini belum diuji melalui simulasi multi-AI, konflik edit bersamaan, atau pemulihan backup. Mekanisme ID manual juga tidak menjamin bebas tabrakan. Pengujian tersebut harus dilakukan sebelum standar ini dipertimbangkan untuk disetujui.

## 13. Riwayat Perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Draf awal standar versioning dan changelog. | PROPOSED |
