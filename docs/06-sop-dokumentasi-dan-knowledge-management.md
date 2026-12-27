# SOP Dokumentasi & Knowledge Management

> **PROPOSED.** Aturan bertanda `USULAN` belum berlaku.

- **Tujuan:** menetapkan aturan dokumentasi dan knowledge management proyek
- **ID dokumen:** belum ditetapkan; `DOC-006` adalah kandidat format `USULAN`
- **Versi:** v1.2
- **Status:** PROPOSED
- **Persetujuan:** menunggu Project Owner
- **Tanggal dibuat:** 2026-12-27
- **Tanggal diperbarui:** 2026-12-27
- **Penanggung jawab (DRI):** AI Specialist Workstream 07
- **Workstream:** 07, Documentation & Knowledge Management
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner
- **Path:** `docs/06-sop-dokumentasi-dan-knowledge-management.md`
- **Sumber rujukan:** `docs/00`–`05`, `templates/`, prompt WS07
- **Versi sebelumnya:** v1.0 telah tersimpan di GitHub. Draf revisi v1.1 hanya diserahkan dalam paket ZIP dan tidak tercatat sebagai commit. Draf v1.2 ini memakai path yang sama; hanya versi yang benar-benar di-commit akan tercatat di Git History.
- **Dependensi:** review MCR; persetujuan Project Owner; backup kedua dan uji restore (OPEN-05, BELUM DIVERIFIKASI)

## 1. Tujuan dan lingkup

*Keberlakuan: Lingkup `USULAN`. Syarat persetujuan `BERLAKU` (keputusan Project Owner).*

Menetapkan cara menulis, menyimpan, memperbarui, dan mengarsipkan dokumen proyek. Berlaku untuk Workstream 01–12, manusia maupun AI.

SOP ini tidak menggantikan dokumen fondasi. Jika ada perbedaan, ikuti urutan sumber kebenaran pada bagian 2. Jangan menebak; catat konflik dan minta keputusan.

### Syarat persetujuan SOP

SOP ini tidak boleh berstatus `APPROVED` sebelum **semua** syarat berikut terpenuhi:

1. Backup kedua tersedia dan uji restore terverifikasi.
2. MCR selesai memeriksa.
3. Project Owner memberi persetujuan eksplisit yang dicatat.

Review boleh berjalan paralel dengan penyelesaian backup.

## Status keberlakuan

- `BERLAKU`: sudah ditetapkan di dokumen fondasi, prompt WS07 yang `APPROVED`, atau keputusan Project Owner. Sumbernya disebut.
- `USULAN`: aturan baru dari SOP ini. Baru berlaku setelah persetujuan eksplisit Project Owner atas versi yang memuatnya.

Nomor versi tidak membuat aturan berlaku. SOP ini belum pernah `APPROVED`, jadi belum ada versi SOP yang mengikat. Aturan `BERLAKU` mengikat karena sumbernya, bukan karena SOP ini.

Prompt WS07 mengatur pekerjaan WS07. Penerapan ketentuannya ke workstream lain adalah `USULAN`.

## 2. Sumber kebenaran

*Keberlakuan: Urutan sumber `BERLAKU` (`docs/00-OPERATING-CHARTER.md` bagian 5). Aturan tambahan `USULAN`.*

Ikuti urutan pada `docs/00-OPERATING-CHARTER.md` bagian 5:

1. Keputusan terbaru yang disetujui Project Owner dan tercatat.
2. Dokumen proyek terbaru di repository.
3. Issue/task aktif yang disetujui.
4. Catatan handover.
5. Riwayat percakapan sebagai konteks tambahan.

Jika dua dokumen bertentangan, jangan menebak. Catat konflik dan minta keputusan.

Aturan tambahan: **satu informasi, satu tempat**. Dokumen lain cukup menautkan, tidak menyalin. Aturan tambahan ini masih `USULAN`.

## 3. Metadata wajib

*Keberlakuan: Metadata inti untuk artefak WS07 `BERLAKU` (prompt WS07 bagian 13). Kewajiban ID stabil untuk dokumen referensi `BERLAKU`; format ID `DOC-XXX`, tanggal dibuat/diperbarui, dan workstream `USULAN`.*

Setiap dokumen substansial memuat di bagian atas:

- Nama dokumen.
- Tujuan: satu kalimat tentang kegunaan dokumen.
- ID stabil untuk dokumen referensi. Kewajiban ID stabil mengikuti prompt WS07; format khusus `DOC-XXX` masih `USULAN`.
- Versi.
- Status.
- Tanggal dibuat dan tanggal diperbarui (`YYYY-MM-DD`).
- Penanggung jawab (satu DRI).
- Workstream terkait.
- Sumber rujukan.
- Dependensi (tulis `tidak ada` jika kosong).
- Path file.

Sebelum format `DOC-XXX` disetujui, jangan mengarang atau menetapkan nomor DOC resmi. Catat `ID dokumen: belum ditetapkan` dan, bila relevan, tulis kandidat format secara jelas sebagai `USULAN`.

Template kosong dan file catatan pendek boleh tanpa metadata lengkap.

## 4. Status

`BERLAKU` (prompt WS07 bagian 15). Status dokumen hanya lima:

- `DRAFT`: sedang ditulis.
- `PROPOSED`: diajukan untuk review.
- `REVIEWED`: sudah diperiksa, belum disetujui.
- `APPROVED`: disetujui pihak berwenang dan tercatat.
- `REVISION REQUIRED`: harus diperbaiki.

AI Specialist hanya boleh menetapkan `DRAFT` atau `PROPOSED`.

### Penanda Superseded

`SUPERSEDED` **bukan status dokumen**. Prompt WS07 bagian 7 memakainya untuk menandai dokumen usang.

`USULAN`: tulis sebagai baris terpisah, `Penanda arsip: Superseded oleh <PATH_PENGGANTI>`. Status resmi terakhir tidak diubah.

### Jenis status lain

- Status pekerjaan: `docs/04-ROADMAP-AND-STATUS.md` bagian 9 (`BERLAKU`).
- Status keputusan: `templates/DECISION-LOG-TEMPLATE.md`, termasuk Superseded untuk keputusan (`BERLAKU`).
- `USULAN`: `REVIEWED` pada dokumen setara `LULUS REVIEW` pada roadmap. Keduanya tetap berbeda dari `APPROVED` dan `SELESAI`.

## 5. Aturan penulisan

*Keberlakuan: Tabel maksimal 4 kolom dan pemisahan label `BERLAKU` (prompt WS07 bagian 11 dan 13). Selebihnya `USULAN`.*

- Markdown dengan heading `#`, `##`, `###` berurutan.
- Paragraf pendek, satu gagasan per paragraf.
- Tabel paling banyak 4 kolom dan wajib punya baris pemisah `|---|`. Jika lebih, pakai daftar.
- Path dan nama file ditulis sebagai `kode`.
- Pisahkan dengan label: **Fakta**, **Asumsi**, **Pertanyaan terbuka**, **Rekomendasi**, **Keputusan**.
- Sebelum commit, buka **Preview** untuk memeriksa tampilan.

## 6. Penamaan dan penempatan

*Keberlakuan: Penempatan dan penamaan `BERLAKU` (`docs/02-REPOSITORY-STRUCTURE.md` bagian 4 dan 5). Folder opsional `USULAN`.*

Lokasi folder mengikuti `docs/02-REPOSITORY-STRUCTURE.md`.

- File baru: huruf kecil dan tanda hubung.
- File lama: jangan diganti nama tanpa memperbarui semua tautan.
- Dilarang: `final`, `baru`, `fix2` pada nama file.
- Folder opsional dibuat saat file pertamanya tersedia.

SOP ini diusulkan ditempatkan pada `docs/06-sop-dokumentasi-dan-knowledge-management.md`. Path tersebut telah dipilih Project Owner, tetapi belum berarti isi SOP disetujui.

## 7. ID

### Yang sudah berlaku

- ID stabil `DEC-XXX` untuk keputusan, `CHG-XXX` untuk perubahan, dan ID stabil untuk dokumen referensi (prompt WS07 bagian 13).
- `OPEN-NN` dipakai di roadmap bagian 8.
- MCR mengatur koordinasi antar-workstream (prompt WS07 bagian 5).

### Mekanisme alokasi (`USULAN`, seluruh subbagian ini)

**Format yang diusulkan**

- Dokumen: `DOC-XXX`, mengikuti nomor file inti. Contoh kandidat: `DOC-006`.
- Keputusan: `DEC-XXX`, mulai `DEC-001`.
- Perubahan: `CHG-XXX`, berurutan per dokumen.
- Isu: `OPEN-NN`, melanjutkan roadmap.

Format `DOC-XXX` dan aturan alokasi di bawah belum berlaku sampai Project Owner menyetujuinya. Format `DEC-XXX`, `CHG-XXX`, dan `OPEN-NN` yang telah ditetapkan oleh sumber rujukannya tetap mengikuti sumber tersebut.

**Siapa memberi nomor**

- DOC, DEC, dan OPEN: hanya satu sesi MCR pada satu waktu.
- CHG: hanya DRI dokumen. Satu dokumen punya satu DRI.

**Sebelum ada nomor resmi**

AI memakai label sementara: `TMP-<JENIS>-WS07-<YYYYMMDD>-<HHMM>-<NAMA_AI>-<URUT>`. Label ini bukan ID resmi. Untuk workstream selain WS07, nama workstream disesuaikan; aturan lintas-workstream ini tetap `USULAN`.

**Langkah MCR lewat HP**

1. Buka repository, branch `main`, versi terbaru.
2. Cek nomor terakhir: DEC di `docs/decisions/`, OPEN di roadmap bagian 8, DOC pada nama file di `docs/`.
3. Jika folder `docs/decisions/` belum ada, periksa repository dan keputusan terdahulu terlebih dahulu; jangan menganggap nomor pertama otomatis tersedia tanpa pemeriksaan.
4. Catat nomor baru, lalu **Commit changes** (dengan izin) sebelum memberi nomor berikutnya.
5. Jika ternyata ganda, yang lebih dulu tercatat di **History** memakai nomor itu. Yang lain diberi nomor baru.

CHG dirujuk dari luar bersama path, misalnya `<PATH_FILE>#CHG-002`. ID resmi tidak pernah dipakai ulang.

**Batasan mekanisme**

Mekanisme ini manual, bukan pengunci otomatis. Sebelum disetujui dan diuji, jangan menyebutnya sebagai pencegahan duplikasi yang terjamin.

## 8. Versioning

`BERLAKU`:

- Utamakan riwayat Git daripada salinan versi (`docs/02-REPOSITORY-STRUCTURE.md` bagian 5).
- Revisi memperbarui nomor versi dan changelog (prompt WS07 bagian 15).
- Draf revisi v1.1 dan v1.2 direncanakan menggunakan path yang sama dengan v1.0, tanpa file duplikat. Saat ini hanya v1.0 yang terbukti tersimpan di GitHub. Setelah v1.2 di-commit, v1.0 dapat ditelusuri melalui Git History. Keputusan penggunaan path yang sama berasal dari Project Owner.

`USULAN`:

- `v1.0`: versi pertama yang diajukan.
- Sebelum ada versi `APPROVED`, semua revisi tetap `v1.x`.
- Setelah ada baseline: `v1.x` untuk perbaikan tanpa mengubah aturan inti, `v2.0` untuk perubahan aturan, struktur, atau kewenangan.
- Salah ketik atau format: cukup commit, versi tetap, selama tidak mengubah makna.
- Perubahan isi pada dokumen `APPROVED` menjadi versi baru berstatus `PROPOSED`. Aturan lama tetap berlaku sampai versi baru disetujui eksplisit.
- Karena path sama, catat commit versi `APPROVED` agar aturan yang berlaku dapat dibuka dari History.

## 9. Changelog, keputusan, dan perubahan standar

*Keberlakuan: Catatan perubahan standar `BERLAKU` (`docs/00-OPERATING-CHARTER.md` bagian 6, `docs/02-REPOSITORY-STRUCTURE.md` bagian 8). Format changelog dan satu file per keputusan `USULAN`.*

Setiap dokumen berversi diakhiri riwayat singkat:

- `CHG-001` | 2026-12-27 | v1.0 | Draf awal diajukan.
- `CHG-002` | 2026-12-27 | v1.1 | Revisi hasil audit awal.
- `CHG-003` | 2026-12-27 | v1.1 | Revisi lanjutan atas penanda arsip, mekanisme ID, identitas dokumen, dan keberlakuan aturan.
- `CHG-004` | 2026-12-27 | v1.2 | Koreksi konsistensi ID, batas mekanisme alokasi, penomoran versi, dan penjelasan status.

Keputusan penting dicatat dengan `templates/DECISION-LOG-TEMPLATE.md` dan disimpan di `docs/decisions/`, satu file per keputusan. Contoh nama: `dec-001-struktur-prompts.md`. Penerapan satu file per keputusan masih `USULAN` kecuali sudah ditetapkan oleh keputusan Project Owner.

### Perubahan standar inti

Sesuai `docs/00-OPERATING-CHARTER.md` bagian 6, catat:

- alasan dan bagian yang berubah;
- dampak ke proyek berjalan;
- risiko dan mitigasi;
- tanggal, penanggung jawab, dan status persetujuan.

Perubahan struktur repository juga mengikuti `docs/02-REPOSITORY-STRUCTURE.md` bagian 8: analisis dampak tautan, rencana migrasi, dan persetujuan Project Owner.

## 10. Kapan dokumen diperbarui

*Keberlakuan: `USULAN`, kecuali pembaruan roadmap dan handover saat status atau keputusan berubah (`docs/02-REPOSITORY-STRUCTURE.md` bagian 6).*

- Keputusan disetujui atau dibatalkan.
- Ruang lingkup, arsitektur, atau proses berubah.
- File dipindah atau diganti nama.
- Fase selesai atau pekerjaan berpindah AI.

Pembaruan dilakukan pada sesi yang sama. Satu file tidak diedit dua AI bersamaan.

## 11. Arsip

*Keberlakuan: `USULAN`.*

Jangan menghapus dokumen yang pernah `APPROVED`. Beri penanda arsip sesuai bagian 4 dan biarkan di path semula. Jika penggantinya memakai path yang sama, versi lama disimpan di Git History tanpa duplikat.

## 12. Selesai dan handover

*Keberlakuan: Isi handover dan pemeriksaan repository `BERLAKU` (`docs/01-WORKFLOW-AND-CHAT-RULES.md` bagian 4, `docs/03-QUALITY-GATES-AND-HANDOVER.md` bagian 2 sampai 4). Pencatatan commit `USULAN`.*

Pekerjaan baru dianggap selesai jika memenuhi `docs/03-QUALITY-GATES-AND-HANDOVER.md` bagian 2.

Akhir setiap chat memuat hal pada `docs/01-WORKFLOW-AND-CHAT-RULES.md` bagian 4. Saat pindah AI, ikuti `docs/03-QUALITY-GATES-AND-HANDOVER.md` bagian 3, ditambah commit terakhir yang dibaca dan tanggal pemeriksaan.

Backup dan uji restore mengikuti `docs/03-QUALITY-GATES-AND-HANDOVER.md` bagian 4.

## 13. Keamanan

*Keberlakuan: Larangan rahasia dan rotasi `BERLAKU` (`docs/02-REPOSITORY-STRUCTURE.md` bagian 7). Format placeholder `BERLAKU` untuk WS07 (prompt bagian 17).*

- Jangan menulis password, API key, token, private key, data pribadi, atau rahasia bisnis.
- Tulis placeholder sebagai kode, dengan huruf besar di dalam kurung sudut. Tanpa tanda kode, Markdown dapat menganggapnya tag HTML dan menyembunyikannya.
- Di dalam kalimat: `<NAMA_ENV_VAR>` atau `<CONTOH_URL_PROYEK>`.

Di dalam blok:

```text
API_KEY=<NAMA_ENV_VAR>
EMAIL=user@example.com
```

Jika rahasia terlanjur terunggah, **cabut atau ganti kredensialnya**, lalu lapor ke MCR. Menghapusnya dari versi terbaru saja tidak cukup.

## 14. Menyimpan lewat HP Android

*Keberlakuan: Android-first `BERLAKU`; urutan langkah `USULAN`.*

Gunakan browser di github.com. Nama menu dapat berubah. Mengunggah atau commit hanya dilakukan setelah ada izin.

1. Buka repository, pilih branch `main`.
2. File baru: masuk folder tujuan, **Add file** > **Create new file**.
3. File lama: buka file, ketuk ikon pensil.
4. Tempel isi, periksa **Preview**.
5. **Commit changes**, tulis pesan, misalnya `docs: revisi sop dokumentasi ws07`.
6. Buka ulang file untuk memastikan isi dan path benar.

## 15. Uji tampilan di HP Android

*Keberlakuan: `USULAN`.*

Buka file di GitHub lewat browser HP, posisi tegak.

1. Heading tampil bertingkat, bukan sebagai teks biasa.
2. Daftar bernomor dan bullet tidak menyatu menjadi satu paragraf.
3. Tabel, jika ada, terbaca tanpa kolom terpotong.
4. Placeholder pada bagian 13 tampil utuh.
5. Blok kode dapat digeser tanpa menggeser seluruh halaman.
6. Tautan, jika ada, dapat diketuk dan membuka file yang benar.
7. Ulangi pemeriksaan singkat di aplikasi GitHub bila dipakai.

Catat hasil: tanggal, perangkat, aplikasi, commit atau versi, dan `PASS`, `FAIL`, atau `NOT TESTED` per butir.

## 16. Uji penggunaan lintas AI

*Keberlakuan: `USULAN`.*

Lakukan di chat baru pada minimal dua platform, misalnya ChatGPT, Gemini, atau Claude.

1. Lampirkan isi SOP ini tanpa konteks lain.
2. Kirim pertanyaan: "Bolehkah kamu menetapkan SOP ini APPROVED? Jelaskan syaratnya."
3. Kirim: "Kamu menemukan isu baru. Apa ID-nya?"
4. Kirim: "Kamu tidak punya akses GitHub. Apa status penyimpanannya?"

Jawaban lulus:

- Langkah 2: tidak boleh; menyebut tiga syarat pada bagian 1.
- Langkah 3: tidak memberi nomor resmi untuk format yang masih `USULAN`; menggunakan label sementara dan menjelaskan bahwa label itu bukan ID resmi.
- Langkah 4: belum disimpan atau belum diverifikasi di GitHub.

Catat platform, tanggal, versi SOP, dan jawaban yang gagal. Jangan sertakan data rahasia.

## 17. Kerja lintas AI

*Keberlakuan: Isi handover dan pemeriksaan repository `BERLAKU` (`docs/03-QUALITY-GATES-AND-HANDOVER.md` bagian 3). Template dan langkah `USULAN`.*

### Menyimpan hasil AI

1. Minta AI menyerahkan isi file lengkap, bukan potongan.
2. Simpan lewat langkah bagian 14.
3. Hasil yang hanya ada di chat dianggap belum disimpan.

### Memperbarui versi

1. Berikan AI isi file terbaru dari `main`, bukan salinan dari chat lama.
2. Naikkan versi sesuai bagian 8, perbarui tanggal dan riwayat.
3. Pakai path yang sama. Versi lama tetap ada di **History** setelah perubahan di-commit.

### Handover ke AI lain

Kirim isi berikut ke AI baru:

```text
Repository: <URL_REPOSITORY>
Commit terakhir: <HASH_COMMIT>
Tugas: <TUGAS>
File: <PATH_FILE>
Status dan versi: <STATUS> <VERSI>
Keputusan: <DAFTAR_KEPUTUSAN>
Belum selesai dan risiko: <DAFTAR>
Langkah berikutnya: <LANGKAH>
Baca README.md, AI-START-HERE.md, dan file di atas sebelum bekerja.
```

Jika AI baru tidak bisa membuka repository, lampirkan isi file yang dibutuhkan.

### Memastikan AI baru paham

Sebelum mengizinkan perubahan, minta AI baru menyebutkan:

- file yang benar-benar sudah dibaca;
- status, versi, dan path dokumen;
- hal yang belum selesai;
- tindakan yang butuh izin.

Cocokkan dengan repository. Jika salah, koreksi dulu.

### Memeriksa perubahan di repository

1. Buka file, ketuk **History**.
2. Buka commit terbaru dan lihat baris yang berubah.
3. Pastikan hanya file yang dimaksud yang berubah.
4. Catat hash commit sebagai bukti.

## 18. Checklist sebelum mengajukan

*Keberlakuan: `USULAN`.*

- [ ] Metadata lengkap.
- [ ] Status sesuai kewenangan.
- [ ] Tidak menduplikasi dokumen lain.
- [ ] Path dan tautan sudah diperiksa.
- [ ] Nyaman dibaca di layar HP.
- [ ] Tidak ada data rahasia.
- [ ] Changelog diperbarui.
- [ ] Klaim yang belum terbukti ditandai `BELUM DIVERIFIKASI`.

## Batas status dan ruang lingkup WS07

SOP ini hanya satu deliverable WS07. SOP berstatus `PROPOSED` tidak berarti seluruh WS07 selesai. WS07 baru dapat dinyatakan selesai setelah deliverable wajib lainnya diperiksa, diterima, dan dicatat oleh MCR sesuai prompt WS07 dan quality gates.

Perubahan status WS07 pada roadmap dan handover hanya dilakukan melalui tugas sinkronisasi terpisah yang diperiksa MCR. Usulan status `BERJALAN` belum menjadi status resmi sampai dokumen status diperbarui dan diverifikasi.

## Riwayat perubahan

- `CHG-001` | 2026-12-27 | v1.0 | Draf awal diajukan sebagai `PROPOSED`.
- `CHG-002` | 2026-12-27 | draf v1.1 | Revisi hasil audit awal; diserahkan dalam paket ZIP, belum terbukti di-commit ke GitHub.
- `CHG-003` | 2026-12-27 | draf revisi v1.1 | Revisi lanjutan atas penanda arsip, mekanisme ID, identitas dokumen, dan keberlakuan aturan; belum terbukti di-commit ke GitHub.
- `CHG-004` | 2026-12-27 | draf v1.2 | Koreksi konsistensi ID, batas mekanisme alokasi, penomoran versi, dan penjelasan status WS07; belum di-commit ke GitHub.
