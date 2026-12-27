# GLOSARIUM DAN STANDAR PENAMAAN DOKUMEN

> **Status: PROPOSED** — usulan WS07, belum berlaku sebelum ditinjau MCR dan disetujui Project Owner.

- **Sistem:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM
- **Workstream:** WS07 — Documentation & Knowledge Management
- **Versi:** v1.1
- **Tanggal:** 2026-12-27
- **DRI:** Documentation & Knowledge Management Specialist
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner
- **Path aktual:** `docs/09-glosarium-dan-standar-penamaan-PROPOSED.md`
- **Rujukan:** `docs/00-OPERATING-CHARTER.md`, `docs/02-REPOSITORY-STRUCTURE.md`, `docs/06-sop-dokumentasi-dan-knowledge-management.md`, dokumen versioning/changelog WS07.

## 1. Tujuan
Menyamakan arti istilah dan memberi pola penamaan yang mudah dipahami, dicari, serta dikelola melalui HP Android.

## 2. Glosarium
| Istilah | Arti sederhana |
|---|---|
| Project Owner | Pemilik proyek yang menentukan tujuan dan persetujuan akhir. |
| MCR | Pusat kendali prioritas, koordinasi, pemeriksaan, dan rekomendasi. |
| AI Specialist | AI dengan tugas khusus sesuai peran dan prompt. |
| Workstream | Jalur pekerjaan khusus dalam sistem. |
| DRI | Satu pihak yang bertanggung jawab langsung atas tugas. |
| Deliverable | Hasil nyata seperti SOP, template, checklist, atau kode. |
| Repository | Tempat penyimpanan file dan riwayat perubahan. |
| Source of Truth | Sumber utama saat ada perbedaan informasi. |
| SOP | Petunjuk kerja standar. |
| Template | Kerangka kosong yang disalin dan diisi berulang. |
| Checklist | Daftar pemeriksaan agar langkah penting tidak terlewat. |
| Knowledge Base | Kumpulan dokumen pengetahuan yang teratur dan mudah dicari. |
| Handover | Serah terima konteks, hasil, bukti, risiko, dan langkah berikutnya. |
| Prompt | Instruksi yang diberikan kepada AI. |
| Git / Commit | Sistem pencatatan perubahan / satu paket perubahan yang disimpan. |
| Git History | Riwayat perubahan yang tercatat. |
| Changelog | Catatan ringkas tentang perubahan. |
| Versioning | Cara memberi nomor versi. |
| Quality Gate | Pemeriksaan wajib sebelum pekerjaan diterima atau dilanjutkan. |
| Acceptance Criteria | Syarat agar hasil dapat diterima. |
| QA | Pemeriksaan dan pengujian kualitas. |
| Security Audit | Pemeriksaan risiko keamanan dan privasi. |
| Backup / Restore | Salinan cadangan / pemulihan dari cadangan. |
| Deployment | Penerbitan aplikasi agar dapat digunakan. |
| Maintenance | Perawatan setelah sistem digunakan. |
| PROPOSED | Usulan yang menunggu review/persetujuan. |
| REVIEWED | Sudah diperiksa, belum otomatis disetujui. |
| APPROVED | Disetujui pihak berwenang dan tercatat. |
| REVISION REQUIRED | Harus diperbaiki. |
| SELESAI | Diterima sesuai kriteria dan kewenangan. |

## 3. Pola penamaan file
Pola berikut masih usulan:
- Gunakan huruf kecil untuk file dokumentasi baru.
- Gunakan tanda hubung `-`.
- Gunakan ekstensi sesuai jenis file, misalnya `.md`.
- Hindari spasi, emoji, dan karakter khusus.
- Hindari nama seperti `final`, `terbaru`, atau `fix2`.
- Jangan mengganti nama file lama yang sudah dirujuk tanpa memeriksa dan memperbarui tautannya.

Contoh:
| Jenis | Contoh |
|---|---|
| SOP | `sop-dokumentasi.md` |
| Peta indeks | `peta-knowledge-base.md` |
| Standar | `standar-versioning.md` |
| Template | `handover-template.md` |
| Checklist | `checklist-review-dokumentasi.md` |
| Handover | `project-handover-YYYY-MM-DD.md` |

Contoh ini bukan instruksi mengganti nama file yang sudah ada. Nomor urut hanya digunakan pada dokumen fondasi yang sudah memiliki urutan resmi. Nomor versi ditulis di metadata, bukan nama file.

## 4. Metadata minimum
Untuk dokumen substansial, gunakan bila relevan: judul, tujuan, sistem/proyek, workstream, versi, status, tanggal, DRI, reviewer, approver, path aktual, rujukan, dan dependensi.

## 5. Status yang tidak boleh disamakan
- LULUS REVIEW bukan APPROVED.
- APPROVED bukan otomatis seluruh workstream SELESAI.
- File diunggah bukan berarti disetujui.
- Backup dibuat bukan berarti restore teruji.
- Pernyataan AI bukan bukti penerimaan Project Owner.

## 6. Aturan penggunaan istilah
Gunakan bahasa Indonesia sederhana saat menjelaskan kepada Project Owner. Istilah teknis boleh digunakan dan dijelaskan saat pertama muncul. Gunakan satu istilah konsisten untuk satu konsep. Laporkan istilah yang bertentangan kepada MCR sebelum mengubah dokumen sumber.

## 7. Hal yang menunggu keputusan
Apakah pola huruf kecil/tanda hubung menjadi wajib; apakah penomoran diterapkan di luar dokumen fondasi; apakah semua dokumen wajib memakai metadata seragam; dan istilah Indonesia/Inggris mana yang resmi. Semua masih usulan.

## 8. Checklist review
- [ ] Istilah mudah dipahami.
- [ ] Tidak bertentangan dengan Operating Charter.
- [ ] Contoh tidak memaksa rename file lama.
- [ ] Konsisten dengan standar versioning.
- [ ] Status PROPOSED terlihat.
- [ ] Path aktual benar.
- [ ] Review MCR selesai.
- [ ] Persetujuan Project Owner dicatat.

## 9. Batasan pengujian
Belum diuji melalui orientasi AI baru, pencarian file di GitHub Android, atau pemeriksaan seluruh nama file repository. Periksa repository sebelum membuat atau mengganti nama file.

## Riwayat Perubahan
| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Draf awal. | PROPOSED |
| v1.1 | 2026-12-27 | Koreksi metadata Path agar sama dengan nama file aktual. | PROPOSED |
