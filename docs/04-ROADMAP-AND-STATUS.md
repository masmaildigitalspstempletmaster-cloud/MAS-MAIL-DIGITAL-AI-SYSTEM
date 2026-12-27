# 04 — ROADMAP & STATUS

**System:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM  
**Last Updated:** 2026-12-27  
**Overall Status:** FOUNDATION ESTABLISHED — PROMPT FACTORY A & B APPROVED — WS07 DELIVERABLE DRAFTS UPLOADED — MCR AUDIT PENDING

## 1. Tujuan dan Aturan Status

Dokumen ini menjadi sumber status resmi pengembangan sistem. GitHub adalah sumber kebenaran versi dokumen dan riwayat perubahan.

- **LULUS REVIEW:** MCR telah memeriksa substansi.
- **APPROVED:** Project Owner memberi persetujuan eksplisit dan keputusan dicatat.
- **SELESAI:** deliverable telah dibuat, diperiksa, dan diterima sesuai kewenangan.
- File diunggah tidak otomatis berarti isinya disetujui.
- Jangan menyatakan upload, pengujian, backup, restore, atau persetujuan tanpa bukti.

## 2. Tahap A — Fondasi Sistem

| Pekerjaan | Status |
|---|---|
| Tujuan, prinsip, hierarki kewenangan | SELESAI |
| Workflow dan aturan percakapan | SELESAI |
| Dokumen fondasi `docs/00–05` | TERSEDIA DI GITHUB |
| Repository dan prompt directory | TERSEDIA DI GITHUB |
| Keputusan struktur folder prompts/ | SELESAI — PENEMPATAN DATAR |
| Backup kedua dan uji pemulihan | BELUM DIVERIFIKASI |

Backup kedua tetap BELUM DIVERIFIKASI. Salinan yang pernah dibuat pada Dropbox dan pemeriksaan sebagian file bukan bukti bahwa seluruh repository dapat dipulihkan dengan benar. Dibutuhkan lokasi backup yang terpisah, cakupan yang jelas, dan uji restore yang tercatat.

## 3. Tahap B — Prompt Factory dan Persetujuan

### 3.1 Prompt Factory A — Workstream 01–06

| Pekerjaan | Status |
|---|---|
| Enam prompt A dan README dibuat | SELESAI |
| Revisi setelah audit | SELESAI |
| Audit substansi MCR | LULUS |
| Persetujuan final Project Owner | APPROVED |

Persetujuan Project Owner tercatat pada 2026-12-27 untuk paket prompt yang telah diaudit, bukan pelaksanaan WS01–06.

### 3.2 Prompt Factory B — Workstream 07–12

| Pekerjaan | Status |
|---|---|
| Enam prompt B dan README dibuat | SELESAI |
| Enam prompt B diunggah dan diperiksa | SELESAI |
| Audit substansi MCR | LULUS |
| Persetujuan final Project Owner | APPROVED |

Persetujuan Project Owner tercatat pada 2026-12-27 untuk paket prompt yang telah diaudit, bukan pelaksanaan WS07–12.

## 4. Tahap C — Dokumen Operasional Workstream

### 4.1 WS07 — Documentation & Knowledge Management

**Status pelaksanaan: BERJALAN — DRAF DELIVERABLE DIUNGGAH, AUDIT MCR MENUNGGU.**

Tujuh kelompok deliverable telah ditemukan di GitHub:

| Deliverable | Path aktual | Status |
|---|---|---|
| SOP Dokumentasi | `docs/06-sop-dokumentasi-dan-knowledge-management.md` | PROPOSED |
| Peta Knowledge Base | `docs/07-peta-knowledge-base-dan-indeks-dokumen.md` | PROPOSED |
| Versioning & Changelog | `docs/08-standar-versioning-changelog-dan-pencatatan-perubahan-PROPOSED.md` | PROPOSED |
| Glosarium & Penamaan | `docs/09-glosarium-dan-standar-penamaan-PROPOSED.md` | PROPOSED |
| Template Handover | `templates/09-template-handover-lintas-ai-PROPOSED.md` | PROPOSED |
| Paket Template Operasional | `templates/PROJECT-OPERATIONAL-TEMPLATES-PROPOSED.md` | PROPOSED |
| Checklist Dokumentasi | `checklists/DOCUMENTATION-QUALITY-CHECKLIST-PROPOSED.md` | PROPOSED |

Catatan:
- File ditemukan dan dibaca pada pemeriksaan GitHub 2026-12-27.
- Beberapa metadata Path di dalam file belum sesuai dengan nama file aktual; perlu diperbaiki.
- Referensi handover di paket template operasional perlu diselaraskan dengan nama file template handover aktual.
- Peta Knowledge Base perlu diperbarui dengan seluruh deliverable WS07.
- `docs/02`, roadmap, dan handover ini sedang diselaraskan melalui paket revisi terpisah.
- Pemeriksaan tampilan Android, uji lintas-AI, dan review semua tautan belum selesai.
- Semua dokumen tetap PROPOSED sampai audit MCR dan persetujuan Project Owner.

### 4.2 Workstream lain

| WS | Bidang | Status |
|---|---|---|
| 01 | Project Intake & Planning | BELUM DIMULAI |
| 02 | Requirement Analysis | BELUM DIMULAI |
| 03 | System Architecture | BELUM DIMULAI |
| 04 | UI/UX Design | BELUM DIMULAI |
| 05 | AI Team & Task Management | BELUM DIMULAI |
| 06 | Prompt Engineering | BELUM DIMULAI |
| 08 | Development & Git Workflow | BELUM DIMULAI |
| 09 | Database & Backend | BELUM DIMULAI |
| 10 | Testing & Quality Assurance | BELUM DIMULAI |
| 11 | Security & Privacy Audit | BELUM DIMULAI |
| 12 | Deployment, Monitoring, Recovery & Maintenance | BELUM DIMULAI |

Setiap workstream menghasilkan artefak yang relevan: SOP, template, checklist, contoh aman, petunjuk penggunaan, quality gates, dan handover. Pengecualian harus dijelaskan dan dicatat.

## 5. Tahap D — Pilot Project

| Pekerjaan | Status |
|---|---|
| Memilih pilot dengan risiko terkendali | BELUM DIMULAI |
| Menetapkan ruang lingkup dan kriteria sukses | BELUM DIMULAI |
| Menerapkan sistem pada proyek nyata | BELUM DIMULAI |
| Mengevaluasi kolaborasi AI dan dokumentasi | BELUM DIMULAI |
| Memperbaiki SOP berdasarkan hasil pilot | BELUM DIMULAI |

## 6. Tahap E — Audit dan Rilis

| Pekerjaan | Status |
|---|---|
| Audit kelengkapan 12 workstream | BELUM DIMULAI |
| Audit konsistensi dokumentasi | BERJALAN — WS07 |
| Audit keamanan dan privasi | BELUM DIMULAI |
| Verifikasi backup dan restore | BELUM DIMULAI |
| Uji prosedur perpindahan AI | BELUM DIMULAI |
| Audit deployment dan maintenance | BELUM DIMULAI |
| Persetujuan rilis standar operasional | BELUM DIMULAI |

## 7. Keputusan Struktur Repository

Seluruh 12 prompt spesialis tetap langsung berada di root folder `prompts/`, bersama `prompts/README.md`.

SOP, template, checklist, dan contoh hasil spesialis disimpan pada folder fungsinya masing-masing. Rincian struktur dan inventaris file terdapat pada `docs/02-REPOSITORY-STRUCTURE.md`.

## 8. Isu Terbuka

| ID | Isu | Tindakan | Status |
|---|---|---|---|
| OPEN-01 | Persetujuan Prompt Factory A | Dicatat berdasarkan instruksi Project Owner | SELESAI |
| OPEN-02 | Persetujuan Prompt Factory B | Dicatat berdasarkan instruksi Project Owner | SELESAI |
| OPEN-03 | Struktur prompts/ | Penempatan datar | SELESAI |
| OPEN-04 | Header status prompt A/B | Periksa konsistensi dan koreksi bila perlu | PERLU VERIFIKASI |
| OPEN-05 | Backup kedua dan uji restore | Dapatkan lokasi backup dan lakukan uji restore | BELUM DIVERIFIKASI |
| OPEN-06 | Sinkronisasi dokumen fondasi | Verifikasi commit docs/02, roadmap, handover | BERJALAN |
| OPEN-07 | Audit tujuh deliverable WS07 | Audit substansi, path, tautan, Android, handover | MENUNGGU REVIEW |
| OPEN-08 | Metadata Path dan referensi WS07 | Selaraskan path aktual dan tautan antar-file | BERJALAN |

## 9. Standar Status

- `BELUM DIMULAI`: belum dikerjakan.
- `BERJALAN`: sedang dikerjakan.
- `MENUNGGU`: menunggu keputusan atau dependensi.
- `PERLU REVIEW`: deliverable menunggu pemeriksaan.
- `LULUS REVIEW`: pemeriksaan lulus, belum tentu disetujui.
- `APPROVED`: persetujuan eksplisit pihak berwenang telah dicatat.
- `SELESAI`: diterima sesuai kewenangan dengan bukti.
- `REVISION REQUIRED`: perlu perbaikan.
- `BELUM DIVERIFIKASI`: bukti belum cukup.

## 10. Prioritas Berikutnya

1. Selesaikan sinkronisasi path, peta indeks, struktur repository, roadmap, dan handover.
2. Audit tujuh deliverable WS07 dan catat temuan.
3. Periksa tampilan Android dan uji handover lintas-AI.
4. Minta persetujuan Project Owner hanya setelah MCR menyatakan hasil audit.
5. Selesaikan backup kedua dan uji restore.
6. Setelah fondasi cukup aman, lanjutkan workstream berikutnya atau jalankan pilot kecil sesuai keputusan MCR dan Project Owner.

## 11. Aturan Handover Antar-AI

Setiap AI menyerahkan:
- Tujuan pekerjaan.
- Status terakhir.
- File dan path.
- Keputusan yang telah disetujui.
- Bukti pemeriksaan.
- Hal yang masih terbuka.
- Risiko dan dependensi.
- Langkah berikutnya.

AI penerima wajib memeriksa repository terbaru.

## 12. Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-26 | Fondasi sistem dan struktur awal repository disiapkan. |
| 2026-12-27 | Prompt Factory A dan B lulus audit substansi dan disetujui Project Owner. |
| 2026-12-27 | Struktur prompts/ diputuskan tetap datar. |
| 2026-12-27 | Tujuh kelompok draf deliverable WS07 ditemukan di GitHub; audit dan sinkronisasi masih berjalan. |
| 2026-12-27 | Backup kedua dan uji restore tetap BELUM DIVERIFIKASI. |

---

**Akhir dokumen — Roadmap & Status**
