# PETA KNOWLEDGE BASE & INDEKS DOKUMEN

**Sistem:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM  
**Workstream:** WS07 — Documentation & Knowledge Management  
**Versi:** v1.0  
**Tanggal:** 2026-12-27  
**Status:** PROPOSED  
**Pemilik/DRI:** Documentation & Knowledge Management Specialist  
**Reviewer:** Master Control Room (MCR)  
**Persetujuan akhir:** Project Owner  
**Path tujuan:** `docs/07-peta-knowledge-base-dan-indeks-dokumen.md`  
**Rujukan utama:** `docs/02-REPOSITORY-STRUCTURE.md`, `docs/06-sop-dokumentasi-dan-knowledge-management.md`  
**Dependensi:** Verifikasi inventaris repository dan persetujuan Project Owner  
**Catatan:** Dokumen ini adalah indeks navigasi. Dokumen sumber tetap menjadi tempat aturan/keputusan resmi dicatat.

---

## 1. Tujuan

Peta Knowledge Base (KB) membantu Project Owner, Operator, MCR, dan AI Specialist menemukan informasi yang benar tanpa harus membaca seluruh repository dari awal.

Prinsip utamanya:
1. Mulai dari halaman awal.
2. Buka dokumen sesuai kebutuhan tugas.
3. Gunakan dokumen yang disetujui sebagai sumber kebenaran.
4. Periksa status dan tanggal dokumen sebelum menggunakannya.
5. Jika ada konflik, jangan menebak; laporkan kepada MCR.

## 2. Cara Menggunakan Peta Ini

### Untuk Project Owner / Operator
1. Buka `README.md`.
2. Baca `AI-START-HERE.md` jika baru mulai atau berpindah akun AI.
3. Periksa `docs/04-ROADMAP-AND-STATUS.md` untuk mengetahui pekerjaan aktif.
4. Buka dokumen atau prompt sesuai tugas.
5. Serahkan keputusan yang memerlukan persetujuan kepada MCR/Project Owner.

### Untuk AI Specialist
1. Baca `AI-START-HERE.md` dan prompt spesialis yang ditugaskan.
2. Baca `docs/00-OPERATING-CHARTER.md` sampai `docs/06-sop-dokumentasi-dan-knowledge-management.md` sesuai relevansi.
3. Periksa roadmap, handover terbaru, dan file sumber terkait.
4. Jangan menganggap ringkasan chat menggantikan pemeriksaan repository.
5. Catat file yang tidak ditemukan atau belum dapat diverifikasi.

## 3. Peta Navigasi Utama

| Mulai dari | Tujuan |
|---|---|
| `README.md` | Gambaran sistem dan pintu masuk repository |
| `AI-START-HERE.md` | Instruksi awal bagi AI baru |
| `docs/00-OPERATING-CHARTER.md` | Prinsip, kewenangan, dan sumber kebenaran |
| `docs/01-WORKFLOW-AND-CHAT-RULES.md` | Aturan kerja dan komunikasi antar-chat |
| `docs/02-REPOSITORY-STRUCTURE.md` | Lokasi dan aturan penempatan file |
| `docs/03-QUALITY-GATES-AND-HANDOVER.md` | Kriteria selesai, quality gates, dan pergantian AI |
| `docs/04-ROADMAP-AND-STATUS.md` | Status, prioritas, dependensi, dan pekerjaan terbuka |
| `docs/05-TOOL-ECOSYSTEM.md` | Panduan pemilihan alat |
| `docs/06-sop-dokumentasi-dan-knowledge-management.md` | SOP dokumentasi dan knowledge management (PROPOSED) |
| Dokumen ini | Peta navigasi dan indeks dokumen |

## 4. Indeks Berdasarkan Kebutuhan

### 4.1 Memulai sistem atau proyek baru
- `README.md` — gambaran sistem.
- `AI-START-HERE.md` — instruksi awal AI.
- `templates/PROJECT-INTAKE-TEMPLATE.md` — formulir ringkas intake proyek.
- `prompts/01-PROJECT-INTAKE-AND-PLANNING-PROMPT.md` — perencanaan proyek.

### 4.2 Mengelola kebutuhan dan desain
- `prompts/02-REQUIREMENT-ANALYSIS-PROMPT.md` — analisis kebutuhan.
- `prompts/03-SYSTEM-ARCHITECTURE-PROMPT.md` — arsitektur sistem.
- `prompts/04-UI-UX-DESIGN-PROMPT.md` — desain pengalaman dan antarmuka.

### 4.3 Mengelola tim AI dan prompt
- `prompts/05-AI-TEAM-AND-TASK-MANAGEMENT-PROMPT.md` — pembagian tugas, peran, dan koordinasi AI.
- `prompts/06-PROMPT-ENGINEERING-PROMPT.md` — pembuatan dan evaluasi prompt.
- `prompts/README.md` — indeks 12 prompt spesialis.

### 4.4 Dokumentasi dan pemindahan konteks
- `docs/06-sop-dokumentasi-dan-knowledge-management.md` — standar dokumentasi (PROPOSED).
- `prompts/07-DOCUMENTATION-AND-KNOWLEDGE-MANAGEMENT-PROMPT.md` — tugas spesialis WS07.
- `docs/03-QUALITY-GATES-AND-HANDOVER.md` — aturan handover lintas AI.
- `handover/PROJECT-HANDOVER-2026-12-26.md` — handover sistem yang tersedia saat peta ini disusun.

### 4.5 Pengembangan dan operasional software
- `prompts/08-DEVELOPMENT-AND-GIT-WORKFLOW-PROMPT.md` — development dan Git.
- `prompts/09-DATABASE-AND-BACKEND-PROMPT.md` — database dan backend.
- `prompts/10-TESTING-AND-QA-PROMPT.md` — pengujian dan QA.
- `prompts/11-SECURITY-AND-PRIVACY-AUDIT-PROMPT.md` — audit keamanan dan privasi.
- `prompts/12-DEPLOYMENT-MONITORING-RECOVERY-AND-MAINTENANCE-PROMPT.md` — deployment, monitoring, recovery, maintenance.

### 4.6 Keputusan, tugas, dan kualitas
- `templates/AI-TASK-TEMPLATE.md` — format penugasan AI.
- `templates/DECISION-LOG-TEMPLATE.md` — format pencatatan keputusan.
- `PROJECT-QUALITY-CHECKLIST.md` — checklist kualitas proyek.
- `docs/04-ROADMAP-AND-STATUS.md` — daftar status dan pekerjaan terbuka.
- `docs/00-OPERATING-CHARTER.md` — hierarki sumber kebenaran dan kewenangan.

## 5. Peta Folder Repository

Struktur berikut merangkum tujuan folder sesuai `docs/02-REPOSITORY-STRUCTURE.md`. Keberadaan folder/file aktual harus tetap diperiksa sebelum membuat atau memindahkan artefak.

| Lokasi | Fungsi |
|---|---|
| Root (`/`) | Halaman awal, instruksi AI, checklist kualitas utama |
| `docs/` | Piagam, aturan kerja, SOP, roadmap, standar, keputusan |
| `docs/decisions/` | Catatan keputusan ADR/DCR |
| `prompts/` | Prompt induk spesialis 01–12 dan indeks prompt |
| `templates/` | Template kosong yang dapat disalin ke proyek baru |
| `checklists/` | Checklist operasional dan quality gates |
| `examples/` | Contoh aman yang sudah disanitasi |
| `handover/` | Catatan perpindahan konteks dan status pekerjaan |

## 6. Inventaris yang Diketahui Saat Penyusunan

Berdasarkan pemeriksaan struktur GitHub pada 2026-12-27:

### Ditemukan
- Root: `README.md`, `AI-START-HERE.md`, `PROJECT-QUALITY-CHECKLIST.md`.
- `docs/`: dokumen 00–06.
- `prompts/`: `README.md` dan prompt spesialis 01–12.
- `templates/`: `AI-TASK-TEMPLATE.md`, `DECISION-LOG-TEMPLATE.md`, `PROJECT-INTAKE-TEMPLATE.md`.
- `handover/`: `PROJECT-HANDOVER-2026-12-26.md`.

### Belum ditemukan sebagai file/folder aktual pada pemeriksaan
- `checklists/` — folder belum ditemukan.
- `examples/` — folder belum ditemukan.
- `docs/decisions/` — folder belum ditemukan.
- File khusus indeks KB selain dokumen ini — belum ada sebelum dokumen ini dibuat.

Catatan: Git tidak menyimpan folder kosong. Folder baru akan tampak di repository setelah memiliki setidaknya satu file. Jangan membuat file placeholder hanya demi menampilkan folder tanpa kebutuhan dan persetujuan.

## 7. Aturan Status Dokumen

Sebelum memakai suatu dokumen, periksa statusnya:
- `DRAFT`: masih disusun.
- `PROPOSED`: diajukan untuk review.
- `REVIEWED`: telah ditinjau, belum tentu disetujui.
- `APPROVED`: disetujui oleh pihak berwenang.
- `REVISION REQUIRED`: harus diperbaiki.

Penanda `SUPERSEDED` hanya menjelaskan bahwa dokumen/versi telah digantikan; bukan status persetujuan.

Jika status tidak tercantum atau bertentangan dengan roadmap/keputusan, tanyakan kepada MCR.

## 8. Aturan Memelihara Indeks

Perbarui peta ini ketika:
1. File inti baru ditambahkan atau dipindahkan.
2. Path atau nama file berubah.
3. Status dokumen inti berubah menjadi `APPROVED` atau `SUPERSEDED`.
4. Workstream menghasilkan deliverable baru yang menjadi rujukan lintas tim.
5. Tautan atau rujukan dalam indeks tidak lagi valid.

Setiap pembaruan harus:
- Memeriksa path aktual di GitHub.
- Mempertahankan dokumen lama yang masih menjadi bukti/riwayat.
- Memperbarui tanggal dan versi dokumen ini.
- Memeriksa ulang tautan dan nama file.
- Memperbarui roadmap/handover jika perubahan memengaruhi status pekerjaan.

## 9. Batasan dan Hal yang Belum Diuji

- Peta ini disusun dari inventaris repository yang tersedia saat pemeriksaan, bukan pemindaian otomatis berkelanjutan.
- Uji navigasi langsung oleh pengguna Android belum dilakukan.
- Uji simulasi AI baru menemukan semua dokumen dalam maksimal tiga klik belum dilakukan.
- Keberadaan dan keterpulihan backup tidak dibuktikan oleh dokumen indeks ini.
- Tautan internal GitHub belum diuji satu per satu melalui perangkat Android.

## 10. Checklist Review

- [x] Tujuan dan cara penggunaan dijelaskan.
- [x] Dokumen inti dan prompt 01–12 dipetakan.
- [x] Template yang diketahui dicantumkan.
- [x] Perbedaan struktur kanonis dan inventaris aktual dijelaskan.
- [x] Status PROPOSED SOP WS07 tidak disamarkan sebagai APPROVED.
- [ ] Semua tautan diuji langsung di GitHub mobile.
- [ ] Uji navigasi bersama Project Owner.
- [ ] Uji simulasi AI baru.
- [ ] Review MCR.
- [ ] Persetujuan Project Owner.

## 11. Keputusan yang Diminta

Dokumen ini diajukan sebagai **PROPOSED** untuk menjadi indeks navigasi resmi repository.

Tidak ada perubahan pada Operating Charter, struktur repository resmi, atau kebijakan status yang diberlakukan oleh dokumen ini. Setiap perubahan kebijakan tetap memerlukan keputusan Project Owner dan pembaruan dokumen sumber yang berwenang.

---

**Akhir dokumen — Peta Knowledge Base & Indeks Dokumen**
