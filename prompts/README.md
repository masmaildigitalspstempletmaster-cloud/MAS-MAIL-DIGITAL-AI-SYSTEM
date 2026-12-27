MAS MAIL DIGITAL — PROMPT DIRECTORY (PROMPT FACTORY A & B)

«Ringkasan Status Paket — diperbarui 2026-12-27

- Prompt Factory A (Workstreams 01–06): LULUS AUDIT SUBSTANSI MASTER CONTROL ROOM — LAYAK DISETUJUI. Persetujuan final Project Owner masih menunggu pencatatan resmi.
- Prompt Factory B (Workstreams 07–12): LULUS REVIEW SUBSTANSI MASTER CONTROL ROOM — MENUNGGU PERSETUJUAN FINAL PROJECT OWNER. Enam prompt dan README tersedia di GitHub. Audit substansi enam prompt telah dilakukan oleh Master Control Room pada 2026-12-27.

Status audit, status persetujuan, dan status pelaksanaan workstream merupakan hal yang berbeda. Kelulusan review tidak otomatis berarti persetujuan final atau pekerjaan spesialis telah dimulai.»

---

PART I — MAS MAIL DIGITAL — PROMPT FACTORY A (WORKSTREAMS 01–06)

«Original English documentation of Prompt Factory A is preserved below.

Header note in existing files (v1.1, 2026-12-27): "PROPOSED — READY FOR MASTER CONTROL ROOM REVIEW"

Latest review status: LULUS AUDIT SUBSTANSI MASTER CONTROL ROOM — LAYAK DISETUJUI. Persetujuan final Project Owner masih menunggu.»

1. Function and boundary

Prompt Factory A creates and maintains six reusable specialist prompts for Workstreams 01–06. It designs prompts; it does not execute those workstreams, implement application code, or grant final approval.

2. Specialist prompt directory (Workstreams 01–06)

1. "01 — Project Intake & Planning" (01-PROJECT-INTAKE-AND-PLANNING-PROMPT.md) — brief, scope baseline, roadmap, milestones, risks, decisions.
2. "02 — Requirement Analysis" (02-REQUIREMENT-ANALYSIS-PROMPT.md) — FR/NFR, user stories, acceptance criteria, traceability, change control.
3. "03 — System Architecture" (03-SYSTEM-ARCHITECTURE-PROMPT.md) — system design, technology evaluation, conceptual data design, ADR, security by design.
4. "04 — UI/UX Design" (04-UI-UX-DESIGN-PROMPT.md) — flows, IA, wireframes, design system, responsive/accessibility, developer handoff.
5. "05 — AI Team & Task Management" (05-AI-TEAM-AND-TASK-MANAGEMENT-PROMPT.md) — authority, roles, DRI, tasks, dependencies, status, AI switching/handover.
6. "06 — Prompt Engineering" (06-PROMPT-ENGINEERING-PROMPT.md) — prompt lifecycle, versioning, tests, evaluation, cross-model portability.

3. Authority and approval

Authority is PROJECT OWNER → MASTER CONTROL ROOM → AI SPECIALISTS.

- Project Owner owns final decisions and approvals.
- Master Control Room owns roadmap, task allocation, coordination, consistency, specialist review, and approval recommendations.
- Specialists create drafts/proposals, self-check, and report evidence. They cannot assume MCR/Owner authority or approve their own work as final.

Standard statuses:

- "DRAFT": work in progress.
- "PROPOSED": specialist submits a complete candidate for review.
- "REVIEWED": reviewed, but not necessarily approved.
- "APPROVED": explicitly granted by Project Owner or authorized approver and recorded.
- "REVISION REQUIRED": reviewer requires correction.

Specialists may set only DRAFT or PROPOSED. Reviewers/MCR may set REVIEWED or REVISION REQUIRED within authority. Never infer approval from silence or a successful self-check.

4. Workstream responsibility boundaries (01–06)

Workstream| Owns| Does not own
01 Project Intake & Planning| brief, scope, roadmap, milestones, priorities, risks, planning| detailed technical architecture or detailed technical requirements
02 Requirement Analysis| FR/NFR, user stories, acceptance criteria, traceability, requirement change control| technical implementation or architecture
03 System Architecture| system components, integrations, conceptual data design, data flow, technology evaluation, ADR, security by design| application coding, independent security audit, database implementation
04 UI/UX Design| user flow, IA, wireframes, design system, UI specs, responsive/accessibility, handoff| frontend implementation or unsupported usability-test claims
05 AI Team & Task Management| role definitions, RACI/DRI, task coordination, dependencies, tracking, AI handover| MCR control, final project approval, unilateral reassignment
06 Prompt Engineering| prompt standards, templates, lifecycle, tests, evaluation, versioning, portability| ownership of Prompt Factory A/B or unreviewed official prompt changes

5. Workstream relationships and usage order (01–06)

Product dependency path: 01 → 02 → 03 and 04. Workstream 04 uses validated user requirements and consults architecture constraints; bounded UX discovery/design may run in parallel when MCR confirms inputs and boundaries.

Cross-workstream support:

- 05 starts early, ideally during intake/planning, so roles, DRI, task boundaries, dependencies, file ownership, review, and handover exist before parallel work begins. It continues throughout the project; it is not a late sequential phase after 04.
- 06 is cross-cutting. It can start when prompt use cases and quality expectations are known. It supports every workstream and does not need to wait for 04.
- Parallel work is allowed when inputs and boundaries are clear: 05 alongside 01; bounded user discovery for 04 alongside 02; 03 architecture and 04 UX exploration once relevant requirements are stable enough. Record assumptions/dependencies; do not invent blockers.

Recommended practical sequence (Stage A–B / Planning–Design):

1. 01 creates project brief and proposed scope; Owner approves baseline.
2. 05 establishes task ownership and coordination early.
3. 02 creates and validates requirement baseline; Owner/authorized approver approves.
4. 03 creates architecture proposals and ADRs; 04 creates flows/design artifacts in coordination.
5. 06 defines and tests prompt standards continuously, in parallel where inputs exist.
6. MCR integrates reviews and recommends approval; Owner makes reserved decisions.

6. How to use a specialist prompt

1. Open the relevant Markdown file in GitHub mobile/browser and copy its complete content into the selected AI chat.
2. Add project-specific inputs and links/paths to current approved documents; never paste credentials or secrets.
3. Require repository/latest-handover inspection. If the AI cannot access GitHub, provide necessary files manually and require it to disclose that limitation.
4. Assign one deliverable/task and one accountable owner. Avoid multiple AIs editing the same file concurrently.
5. Require exact output paths, evidence, status, open questions, and handover.
6. Submit specialist results to MCR review; do not treat them as approved automatically.

Prompts are platform-agnostic. If a platform lacks repository access, diagrams, file creation, or another capability, use a supported text/browser alternative and disclose the limitation.

7. Review by Master Control Room

MCR checks scope, authority, consistency, evidence, traceability, acceptance criteria, security, dependencies, and handover. It records findings and sets REVIEWED or REVISION REQUIRED. The authorized approver explicitly records APPROVED when satisfied. Specialist self-review is not MCR review.

8. Documentation and repository rules

- GitHub is the canonical versioned source; preserve file names and paths.
- Keep a separate backup for important documents and periodically test restoration.
- Use Markdown readable on Android; avoid mandatory desktop/terminal steps.
- Never store credentials, tokens, private keys, customer data, or confidential business data in the repository.
- Update version/changelog when official prompts change; preserve Git history.
- Do not modify foundation documents or Workstreams 07–12 as part of Prompt Factory A.

9. Revision and status (Prompt Factory A)

Version 1.1 consolidates the audit requirements: authority hierarchy, standardized statuses, workstream boundaries, approval/change control, specialist-specific deliverables, and cross-cutting treatment of Workstreams 05 and 06.

Master Control Room audit on 2026-12-27: PASSED — LAYAK DISETUJUI. Final Project Owner "APPROVED" record is still pending.

10. Master Control Room checklist (Prompt Factory A)

- [x] Six prompt files (01–06) exist and open in repository.
- [x] All six use the same 17-section core structure.
- [x] Authority hierarchy and status rules are consistent.
- [x] Workstream boundaries do not conflict.
- [x] README sequence and parallel-work guidance match the prompts.
- [x] Inputs, outputs, acceptance criteria, review, storage, security, and handover are actionable.
- [x] Android-first and cross-platform constraints are explicit.
- [x] GitHub contents verified on branch "main".
- [ ] Final Project Owner "APPROVED" record noted in repository.

---

BAGIAN II — MAS MAIL DIGITAL — PROMPT FACTORY B (WORKSTREAMS 07–12)

«Status paket: LULUS REVIEW SUBSTANSI MASTER CONTROL ROOM — MENUNGGU PERSETUJUAN FINAL PROJECT OWNER

Standar prompt: v1.1-B (20 bagian wajib berbahasa Indonesia) | Tanggal audit: 2026-12-27

Enam prompt spesialis dan README telah tersedia di GitHub dan diperiksa oleh Master Control Room. Audit ini merupakan review substansi, bukan persetujuan final Project Owner dan bukan pernyataan bahwa pekerjaan spesialis Workstream 07–12 telah dimulai.»

11. Fungsi dan Batas Kewenangan Prompt Factory B

Prompt Factory B merancang dan memelihara enam Master Prompt spesialis untuk Workstream 07–12 dalam Bahasa Indonesia yang jelas dan profesional. Prompt Factory B hanya membuat prompt—tidak menjalankan pekerjaan spesialis Workstream 07–12, tidak mengubah kode/infrastruktur proyek, tidak mengubah dokumen fondasi, dan tidak memberikan persetujuan akhir.

Hierarki kewenangan tetap tunggal dan seragam: Project Owner → Master Control Room (MCR) → AI Specialist.

12. Direktori Prompt Spesialis (Workstreams 07–12)

7. "07 — Documentation & Knowledge Management" (07-DOCUMENTATION-AND-KNOWLEDGE-MANAGEMENT-PROMPT.md) — standar dokumentasi, struktur Knowledge Base, ADR/DCR, changelog, versioning, konteks lintas AI, handover.
8. "08 — Development & Git Workflow" (08-DEVELOPMENT-AND-GIT-WORKFLOW-PROMPT.md) — workflow kode, Git/GitHub, branching, commit convention, PR/code review, integrasi multi-AI Developer, anti-konflik, backup kode.
9. "09 — Database & Backend" (09-DATABASE-AND-BACKEND-PROMPT.md) — perencanaan database, skema & relasi, API design, auth/authz, keamanan DB, backup/restore, opsi Supabase atau Google Sheets/Apps Script sesuai kebutuhan.
10. "10 — Testing & Quality Assurance" (10-TESTING-AND-QA-PROMPT.md) — strategi uji, test plan/case, uji fungsional/integrasi/API/regresi/UAT, bug report, severity/priority, quality gates, bukti uji, release readiness.
11. "11 — Security & Privacy Audit" (11-SECURITY-AND-PRIVACY-AUDIT-PROMPT.md) — audit keamanan & privasi independen, akses/auth/authz, manajemen secrets, DB/API/repo/backup/privasi, penilaian risiko, laporan temuan & remediasi.
12. "12 — Deployment, Monitoring, Recovery & Maintenance" (12-DEPLOYMENT-MONITORING-RECOVERY-AND-MAINTENANCE-PROMPT.md) — rencana rilis, opsi hosting (GitHub Pages/Google Sites/Hostinger/Vercel/Cloudflare), environment, monitoring, disaster recovery, restore test, rollback, maintenance.

«Catatan penempatan file: Seluruh prompt Factory A dan B ditempatkan datar langsung di dalam folder "prompts/" sesuai struktur aktual repository saat ini. Dokumen "docs/02-REPOSITORY-STRUCTURE.md" masih menggambarkan usulan subfolder "prompt-factory-a/", "prompt-factory-b/", dan "specialist/". Perbedaan antara struktur usulan dan struktur aktual dicatat sebagai isu tata kelola repository untuk keputusan MCR/Project Owner. Tidak ada pemindahan file yang dilakukan melalui README ini.»

13. Batas Tanggung Jawab Workstream 07–12

Workstream| Memiliki (Owns)| Tidak Memiliki (Does not own)
07 Documentation & Knowledge Management| standar dokumentasi, struktur KB, versioning dokumen, glosarium, format keputusan & handover lintas AI| substansi teknis WS 03/08/09/10/11/12, RACI/DRI tim (WS 05), standar prompt (WS 06)
08 Development & Git Workflow| workflow pengembangan, Git/GitHub, branching, commit, PR/code review, integrasi multi-AI Dev, anti-konflik file| perubahan arsitektur (WS 03), desain UI (WS 04), lulus QA independen (WS 10), audit keamanan independen (WS 11)
09 Database & Backend| perencanaan DB, skema, relasi, API design, backend, auth/authz, backup & recovery data| perubahan requirement bisnis (WS 02), standar Git (WS 08), audit keamanan independen (WS 11), hosting/monitoring menyeluruh (WS 12)
10 Testing & QA| test strategy/plan/case, uji fungsional/integrasi/API/regresi/UAT, bug report, bukti uji, release readiness| mengubah kode produksi (WS 08), skema produksi (WS 09), konfigurasi server (WS 12), atau audit keamanan mendalam (WS 11)
11 Security & Privacy Audit| threat/risk review, audit baca-saja akses/secrets/DB/API/repo/backup/privasi, temuan "SEC-XXX", verifikasi remediasi| mengubah kode/policy/server produksi secara langsung, uji fungsional/UAT (WS 10), keputusan risk acceptance akhir
12 Deployment, Monitoring, Recovery & Maintenance| rencana rilis, pilihan hosting, environment, monitoring, rollback, disaster recovery, restore test, maintenance| melewati gerbang WS 10 & WS 11 tanpa persetujuan Owner, menulis ulang fitur/skema inti (WS 08/09)

Aturan independensi kunci: Workstream 10 (QA) dan 11 (Security) memeriksa dan menguji hasil Workstream 08, 09, dan 12 secara objektif tanpa mengambil alih pelaksanaan teknisnya.

14. Peta Hubungan & Urutan Penggunaan Lengkap (Workstream 01–12)

Jalur produk utama (berurutan dengan ruang paralel terkendali):

- "01 Intake & Planning" → "02 Requirement Analysis" → "03 System Architecture" & "04 UI/UX Design" → "08 Development & Git" & "09 Database & Backend" → "10 Testing & QA" & "11 Security & Privacy Audit" → "12 Deployment, Monitoring, Recovery & Maintenance".

Jalur pendukung lintas workstream (berjalan paralel sejak awal):

- 05 AI Team & Task Management — aktif sejak awal proyek untuk peran, DRI, dependensi, anti-konflik, dan handover.
- 06 Prompt Engineering — lintas fungsi untuk standar, pengujian, versi, dan portabilitas prompt di semua workstream.
- 07 Documentation & Knowledge Management — lintas fungsi untuk standar dokumentasi, indeks Knowledge Base, keputusan/perubahan, dan paket handover seluruh workstream (01–12).

Urutan praktis penggunaan prompt 01–12:

1. Pastikan seluruh prompt yang akan dipakai sudah diperiksa Master Control Room dan disetujui Project Owner. Jangan langsung menggunakan prompt berstatus "DRAFT" atau "PROPOSED" sebagai standar resmi tanpa persetujuan.
2. Mulai dari 01, didampingi sejak awal oleh 05 (tata kelola tugas) dan 07 (standar dokumentasi/Knowledge Base).
3. Jalankan 02 untuk mengunci kebutuhan dan acceptance criteria yang dapat diuji.
4. Jalankan 03 dan 04 secara terkoordinasi; gunakan 06 kapan saja dibutuhkan untuk standarisasi/evaluasi prompt lintas AI.
5. Terapkan 08 (workflow Git & anti-konflik) dan 09 (database/backend jika proyek membutuhkan persistensi data).
6. Lakukan pemeriksaan independen oleh 10 (Testing & QA) dan 11 (Security & Privacy Audit) terhadap hasil 08, 09, serta rencana rilis 12.
7. Jalankan 12 setelah gerbang QA, Security, dan persetujuan Go/No-Go Project Owner terpenuhi, lalu perbarui dokumentasi operasional bersama 07.

15. Keselarasan Format Prompt Factory A (v1.1) vs B (v1.1-B)

Prompt Factory B menggunakan 20 bagian wajib berbahasa Indonesia. Struktur ini mempertahankan seluruh prinsip inti Prompt Factory A v1.1, sekaligus memperjelas kebutuhan operasional melalui bagian Tools, Android-first, Prosedur Revisi, dan Larangan Klaim Selesai Tanpa Bukti.

Beberapa ketentuan inti disusun ulang dan dipisahkan agar lebih mudah digunakan oleh AI spesialis lintas platform. Karena itu, struktur B merupakan pengembangan dan penyusunan ulang standar A, bukan sekadar penambahan tiga bagian.

16. Cara Menggunakan Prompt 07–12 (Android-First)

1. Buka file prompt yang dibutuhkan di GitHub (aplikasi Android atau browser), salin isi lengkapnya.
2. Tempel ke percakapan AI baru (ChatGPT, Gemini, Claude, dll.) bersama input spesifik proyek dan tautan/path dokumen yang telah disetujui.
3. Jangan pernah menempelkan API key, password, token, atau data pribadi nyata.
4. Tugaskan satu deliverable dan satu pemilik (DRI); hindari dua AI mengedit file yang sama secara bersamaan.
5. Minta laporan akhir berisi path file, hasil Quality Gates, bukti pemeriksaan, dan catatan handover.
6. Serahkan hasil spesialis kepada Master Control Room untuk ditinjau sebelum dinyatakan disetujui.

17. Checklist Review Master Control Room (Prompt Factory B)

- [x] Enam file prompt (07–12) tersedia dan terbuka normal di folder "prompts/".
- [x] Setiap prompt memuat 20 bagian wajib dalam Bahasa Indonesia profesional.
- [x] Hierarki kewenangan ("Project Owner → MCR → AI Specialist") dan status resmi konsisten dengan Prompt Factory A.
- [x] Batas kewenangan jelas; WS 10 & 11 memeriksa WS 08, 09, dan 12 tanpa mengambil alih implementasi.
- [x] Tidak memaksakan satu vendor database/hosting; pilihan mengikuti kebutuhan proyek.
- [x] Tidak ditemukan instruksi yang meminta penyimpanan rahasia/kredensial di repository; placeholder aman digunakan.
- [x] Panduan ramah HP Android dan portabel lintas platform AI.
- [x] Isi tujuh file dan keberadaan file di GitHub diperiksa oleh MCR pada 2026-12-27.
- [x] Review substansi Master Control Room lulus.
- [ ] Persetujuan final Project Owner dicatat resmi.
- [ ] Isu perbedaan struktur folder pada "docs/02-REPOSITORY-STRUCTURE.md" diputuskan dan disinkronkan jika diperlukan.

18. Source References

Read and follow:

- "README.md"
- "AI-START-HERE.md"
- "PROJECT-QUALITY-CHECKLIST.md"
- "docs/00-OPERATING-CHARTER.md"
- "docs/01-WORKFLOW-AND-CHAT-RULES.md"
- "docs/02-REPOSITORY-STRUCTURE.md"
- "docs/03-QUALITY-GATES-AND-HANDOVER.md"
- "docs/04-ROADMAP-AND-STATUS.md"
- "docs/05-TOOL-ECOSYSTEM.md"
- "templates/AI-TASK-TEMPLATE.md"
- "templates/DECISION-LOG-TEMPLATE.md"
- "templates/PROJECT-INTAKE-TEMPLATE.md"
- "handover/PROJECT-HANDOVER-2026-12-26.md"

---

Akhir dokumen Prompt Directory.

Dokumen ini wajib diperbarui jika ada perubahan resmi pada prompt, status review, persetujuan Project Owner, atau struktur repository.
