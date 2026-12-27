# GLOSARIUM DAN STANDAR PENAMAAN DOKUMEN

> **Status: PROPOSED** — usulan standar WS07. Tidak menjadi aturan wajib sebelum ditinjau MCR dan disetujui Project Owner.

- **Sistem:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM
- **Workstream:** WS07 — Documentation & Knowledge Management
- **Versi:** v1.0
- **Tanggal:** 2026-12-27
- **DRI:** Documentation & Knowledge Management Specialist
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner
- **Path usulan:** `docs/09-glosarium-dan-standar-penamaan-dokumen.md`
- **Rujukan:** `docs/00-OPERATING-CHARTER.md`, `docs/02-REPOSITORY-STRUCTURE.md`, `docs/06-sop-dokumentasi-dan-knowledge-management.md`, dokumen versioning/changelog WS07.

---

## 1. Tujuan

Dokumen ini menyamakan arti istilah yang sering dipakai dan memberi pola penamaan yang mudah dipahami, dicari, serta dikelola melalui HP Android.

## 2. Glosarium

| Istilah | Arti sederhana |
|---|---|
| Project Owner | Pemilik proyek yang menentukan tujuan dan memberi persetujuan akhir. |
| MCR (Master Control Room) | Pusat kendali yang mengatur prioritas, koordinasi, pemeriksaan, dan rekomendasi. |
| AI Specialist | AI yang diberi tugas khusus sesuai peran dan prompt. |
| Workstream (WS) | Jalur pekerjaan khusus dalam sistem, misalnya WS07 untuk dokumentasi. |
| DRI (Directly Responsible Individual) | Satu pihak yang bertanggung jawab langsung menyelesaikan suatu tugas. |
| Deliverable | Hasil nyata pekerjaan, misalnya SOP, template, checklist, atau kode. |
| Repository | Tempat penyimpanan proyek dan riwayat perubahan; pada sistem ini menggunakan GitHub. |
| Source of Truth | Sumber utama yang menjadi acuan ketika ada perbedaan informasi. |
| SOP | Petunjuk kerja standar yang menjelaskan cara melakukan pekerjaan secara konsisten. |
| Template | Kerangka kosong yang disalin dan diisi berulang kali. |
| Checklist | Daftar pemeriksaan agar langkah penting tidak terlewat. |
| Knowledge Base (KB) | Kumpulan dokumen pengetahuan yang teratur dan mudah dicari. |
| Handover | Serah terima konteks, hasil, bukti, risiko, dan langkah berikutnya kepada orang/AI lain. |
| Prompt | Instruksi yang diberikan kepada AI untuk menjalankan peran atau tugas. |
| Git | Sistem pencatatan perubahan file dari waktu ke waktu. |
| Commit | Catatan satu paket perubahan yang disimpan ke Git. |
| Git History | Riwayat commit yang membantu melihat perubahan terdahulu. |
| Branch | Jalur kerja terpisah agar perubahan dapat dikerjakan tanpa langsung mengubah jalur utama. |
| Changelog | Catatan ringkas tentang apa yang berubah pada suatu dokumen atau produk. |
| Versioning | Cara memberi nomor versi untuk membedakan revisi. |
| Quality Gate | Titik pemeriksaan yang harus dilewati sebelum pekerjaan lanjut atau diterima. |
| Acceptance Criteria | Syarat yang harus dipenuhi agar hasil dapat diterima. |
| QA (Quality Assurance) | Proses memastikan kualitas melalui pemeriksaan dan pengujian. |
| Security Audit | Pemeriksaan risiko keamanan dan privasi. |
| Backup | Salinan cadangan untuk membantu pemulihan ketika data utama hilang/rusak. |
| Restore/Recovery | Proses mengembalikan data atau sistem dari cadangan. |
| Deployment | Proses menerbitkan aplikasi agar dapat digunakan. |
| Maintenance | Perawatan dan perbaikan sistem setelah digunakan. |
| PROPOSED | Usulan yang menunggu pemeriksaan atau persetujuan. |
| REVIEWED | Sudah diperiksa, tetapi belum otomatis disetujui. |
| APPROVED | Disetujui oleh pihak yang berwenang. |
| REVISION REQUIRED | Harus diperbaiki sebelum dapat diterima. |
| SELESAI | Pekerjaan diterima sesuai kriteria dan kewenangannya. |

## 3. Pola Penamaan File

### 3.1 Prinsip umum

Usulan pola:
- Gunakan huruf kecil untuk nama file dokumentasi baru.
- Gunakan tanda hubung `-` sebagai pemisah kata.
- Gunakan ekstensi sesuai jenis file, misalnya `.md` untuk Markdown.
- Hindari spasi, emoji, dan karakter khusus.
- Nama file menjelaskan isi, bukan klaim kualitas seperti `final`, `terbaru`, atau `fix2`.
- Jangan mengganti nama file lama yang sudah dirujuk tanpa memeriksa dan memperbarui tautannya.

### 3.2 Contoh nama file

| Jenis | Contoh |
|---|---|
| SOP | `sop-dokumentasi-dan-knowledge-management.md` |
| Peta indeks | `peta-knowledge-base-dan-indeks-dokumen.md` |
| Standar | `standar-versioning-dan-changelog.md` |
| Template | `handover-template.md` |
| Checklist | `checklist-review-dokumentasi.md` |
| Keputusan | `decision-record-judul-singkat.md` |
| Handover | `project-handover-YYYY-MM-DD.md` |

Contoh di atas adalah pola usulan, bukan instruksi untuk mengganti nama semua file yang sudah ada.

### 3.3 Nomor urut dokumen

Nomor urut seperti `00-`, `01-`, dan seterusnya boleh digunakan pada dokumen fondasi yang memang sudah memiliki urutan resmi. Jangan menambahkan nomor urut baru secara sembarangan karena dapat menimbulkan benturan atau mengubah urutan navigasi.

### 3.4 Nomor versi

Nomor versi sebaiknya ditulis di dalam metadata dokumen, bukan pada nama file. Riwayat file dan versi sebelumnya ditelusuri melalui Git History sesuai standar versioning yang telah diusulkan.

## 4. Metadata minimum dokumen

Untuk dokumen standar/SOP, gunakan metadata berikut bila relevan:

- Judul
- Sistem/proyek
- Workstream
- Versi
- Tanggal
- Status
- DRI/penanggung jawab
- Reviewer
- Approver
- Path
- Rujukan/dependensi

Template kosong atau catatan sederhana tidak perlu dipaksa memiliki semua metadata jika tidak relevan.

## 5. Istilah dan status yang tidak boleh disamakan

- `LULUS REVIEW` bukan `APPROVED`.
- `APPROVED` bukan otomatis berarti seluruh workstream `SELESAI`.
- File sudah diunggah bukan berarti isinya sudah disetujui.
- Backup sudah dibuat bukan berarti restore sudah berhasil diuji.
- AI menyatakan selesai bukan bukti penerimaan Project Owner.

## 6. Aturan penggunaan istilah

1. Gunakan istilah Indonesia sederhana ketika menjelaskan pekerjaan kepada Project Owner.
2. Istilah teknis boleh ditulis dalam bahasa Inggris jika itu istilah umum, lalu jelaskan artinya saat pertama kali digunakan.
3. Gunakan satu istilah yang konsisten untuk satu konsep.
4. Jangan menciptakan singkatan baru tanpa kebutuhan.
5. Jika dua dokumen memakai istilah berbeda untuk konsep yang sama, laporkan kepada MCR sebelum mengubah dokumen sumber.

## 7. Hal yang masih menunggu keputusan

- Apakah pola huruf kecil dan tanda hubung menjadi standar wajib untuk semua file baru.
- Apakah dokumen bernomor urut hanya digunakan untuk fondasi atau juga untuk SOP WS07.
- Apakah semua dokumen wajib memakai metadata minimum yang sama.
- Apakah istilah bahasa Indonesia/Inggris tertentu perlu ditetapkan sebagai istilah resmi.

Tidak ada keputusan pada bagian ini yang dianggap berlaku sebelum persetujuan Project Owner.

## 8. Checklist review

- [ ] Istilah dijelaskan dengan bahasa sederhana.
- [ ] Tidak ada definisi yang bertentangan dengan Operating Charter.
- [ ] Contoh nama file tidak memaksa rename file lama.
- [ ] Pola nomor versi konsisten dengan standar versioning.
- [ ] Status PROPOSED terlihat jelas.
- [ ] Project Owner dapat memahami istilah utama.
- [ ] Review MCR selesai.
- [ ] Persetujuan Project Owner dicatat.

## 9. Batasan dan pengujian

Dokumen ini belum diuji melalui sesi orientasi AI baru, uji pencarian file di GitHub Android, atau pemeriksaan semua nama file repository. Inventaris nama file dapat berubah; periksa repository sebelum membuat atau mengganti nama file.

## 10. Riwayat Perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Draf awal glosarium dan standar penamaan. | PROPOSED |
