# PETA KNOWLEDGE BASE & INDEKS DOKUMEN

**Sistem:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM  
**Workstream:** WS07 — Documentation & Knowledge Management  
**Versi:** v1.1 (draf sinkronisasi)  
**Tanggal:** 2026-12-27  
**Status:** PROPOSED  
**DRI:** Documentation & Knowledge Management Specialist  
**Reviewer:** Master Control Room (MCR)  
**Approver:** Project Owner  
**Path:** `docs/07-peta-knowledge-base-dan-indeks-dokumen.md`

> Indeks ini membantu menemukan dokumen. Aturan resmi tetap berada pada dokumen sumber dan keputusan Project Owner yang tercatat.

## 1. Cara Memulai

**Project Owner/operator**
1. Buka `README.md`.
2. Buka `AI-START-HERE.md` jika memulai sesi AI baru.
3. Periksa `docs/04-ROADMAP-AND-STATUS.md`.
4. Buka prompt dan dokumen yang sesuai tugas.

**AI Specialist**
1. Baca `README.md`, `AI-START-HERE.md`, dan prompt workstream yang ditugaskan.
2. Baca `docs/00-OPERATING-CHARTER.md` serta dokumen fondasi yang relevan.
3. Periksa roadmap dan handover terbaru.
4. Buka file sumber dari GitHub; jangan hanya mengandalkan ringkasan chat.
5. Catat file yang tidak ditemukan atau belum diuji.

## 2. Dokumen Fondasi

| Dokumen | Kegunaan |
|---|---|
| `docs/00-OPERATING-CHARTER.md` | Prinsip, kewenangan, sumber kebenaran |
| `docs/01-WORKFLOW-AND-CHAT-RULES.md` | Cara kerja dan aturan percakapan |
| `docs/02-REPOSITORY-STRUCTURE.md` | Struktur dan penempatan file |
| `docs/03-QUALITY-GATES-AND-HANDOVER.md` | Kriteria selesai, pemeriksaan, handover |
| `docs/04-ROADMAP-AND-STATUS.md` | Status, prioritas, isu terbuka |
| `docs/05-TOOL-ECOSYSTEM.md` | Ekosistem dan pemilihan alat |

## 3. Prompt Spesialis 01–12

Semua prompt induk berada langsung di `prompts/`:
1. `prompts/01-PROJECT-INTAKE-AND-PLANNING-PROMPT.md`
2. `prompts/02-REQUIREMENT-ANALYSIS-PROMPT.md`
3. `prompts/03-SYSTEM-ARCHITECTURE-PROMPT.md`
4. `prompts/04-UI-UX-DESIGN-PROMPT.md`
5. `prompts/05-AI-TEAM-AND-TASK-MANAGEMENT-PROMPT.md`
6. `prompts/06-PROMPT-ENGINEERING-PROMPT.md`
7. `prompts/07-DOCUMENTATION-AND-KNOWLEDGE-MANAGEMENT-PROMPT.md`
8. `prompts/08-DEVELOPMENT-AND-GIT-WORKFLOW-PROMPT.md`
9. `prompts/09-DATABASE-AND-BACKEND-PROMPT.md`
10. `prompts/10-TESTING-AND-QA-PROMPT.md`
11. `prompts/11-SECURITY-AND-PRIVACY-AUDIT-PROMPT.md`
12. `prompts/12-DEPLOYMENT-MONITORING-RECOVERY-AND-MAINTENANCE-PROMPT.md`

Gunakan `prompts/README.md` sebagai indeks prompt.

## 4. Dokumen WS07 — Dokumentasi & Knowledge Management

| Path aktual | Fungsi | Status |
|---|---|---|
| `docs/06-sop-dokumentasi-dan-knowledge-management.md` | SOP dokumentasi | PROPOSED |
| `docs/07-peta-knowledge-base-dan-indeks-dokumen.md` | Peta navigasi repository | PROPOSED |
| `docs/08-standar-versioning-changelog-dan-pencatatan-perubahan-PROPOSED.md` | Aturan versi dan catatan perubahan | PROPOSED |
| `docs/09-glosarium-dan-standar-penamaan-PROPOSED.md` | Istilah dan pola nama file | PROPOSED |
| `templates/09-template-handover-lintas-ai-PROPOSED.md` | Serah terima antar-AI | PROPOSED |
| `templates/PROJECT-OPERATIONAL-TEMPLATES-PROPOSED.md` | Brief, task, risk, change request, catatan sesi | PROPOSED |
| `checklists/DOCUMENTATION-QUALITY-CHECKLIST-PROPOSED.md` | Pemeriksaan kualitas dokumen | PROPOSED |

Nama dan path di atas mengikuti file yang ditemukan di GitHub pada 2026-12-27. Jangan mengasumsikan nama tujuan tanpa akhiran `-PROPOSED` sudah tersedia.

## 5. Template dan Checklist Lain

Template yang ditemukan sebelum paket WS07:
- `templates/AI-TASK-TEMPLATE.md`
- `templates/DECISION-LOG-TEMPLATE.md`
- `templates/PROJECT-INTAKE-TEMPLATE.md`

Checklist root:
- `PROJECT-QUALITY-CHECKLIST.md`

Checklist WS07:
- `checklists/DOCUMENTATION-QUALITY-CHECKLIST-PROPOSED.md`

## 6. Handover

Handover sistem:
- `handover/PROJECT-HANDOVER-2026-12-26.md`

Template handover:
- `templates/09-template-handover-lintas-ai-PROPOSED.md`

Selalu periksa handover paling baru sebelum melanjutkan pekerjaan lama.

## 7. Fungsi Folder

| Folder | Fungsi | Kondisi pemeriksaan |
|---|---|---|
| `docs/` | Fondasi, SOP, standar, roadmap, indeks | Ada |
| `prompts/` | README dan prompt induk 01–12 | Ada |
| `templates/` | Template kosong | Ada |
| `checklists/` | Checklist operasional | Ada setelah file WS07 diunggah |
| `handover/` | Handover | Ada |
| `examples/` | Contoh aman yang disanitasi | Belum ditemukan |
| `docs/decisions/` | Catatan keputusan | Belum ditemukan |

Git tidak menyimpan folder kosong. Folder baru tampak setelah berisi file.

## 8. Aturan Sumber Kebenaran

Jika ada konflik, ikuti urutan pada `docs/00-OPERATING-CHARTER.md`:
1. Keputusan terbaru yang disetujui Project Owner dan tercatat.
2. Dokumen proyek terbaru di repository.
3. Issue/task aktif yang disetujui.
4. Handover.
5. Riwayat percakapan sebagai konteks tambahan.

Jangan menganggap dokumen PROPOSED sebagai aturan berlaku.

## 9. Pemeliharaan Indeks

Perbarui indeks ketika:
- File inti ditambahkan, dipindahkan, atau diganti nama.
- Status dokumen berubah.
- Workstream menghasilkan artefak yang menjadi rujukan lintas tim.
- Tautan/path berubah.

Setelah pembaruan, periksa path di GitHub, tautan internal, roadmap, dan handover.

## 10. Batasan Pengujian

- Inventaris ini adalah snapshot pemeriksaan 2026-12-27.
- Semua tautan belum diuji satu per satu melalui GitHub Android.
- Uji navigasi oleh Project Owner belum dilakukan.
- Simulasi AI baru mencari dokumen dalam maksimal tiga klik belum dilakukan.
- Backup/restore tidak dibuktikan oleh indeks ini.

## 11. Checklist

- [x] Prompt 01–12 dicantumkan.
- [x] Tujuh kelompok deliverable WS07 dicantumkan.
- [x] Path aktual file WS07 dicantumkan.
- [x] Folder yang belum ditemukan diberi keterangan.
- [ ] Semua tautan diuji di Android.
- [ ] Uji navigasi bersama Project Owner.
- [ ] Simulasi AI baru.
- [ ] Audit MCR dan persetujuan Project Owner.

## 12. Riwayat Perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Peta awal repository. | PROPOSED |
| v1.1 | 2026-12-27 | Sinkronisasi inventaris tujuh deliverable WS07 dan path aktual. | PROPOSED |
