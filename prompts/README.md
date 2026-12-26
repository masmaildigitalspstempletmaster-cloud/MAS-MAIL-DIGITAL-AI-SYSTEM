# MAS MAIL DIGITAL — PROMPT FACTORY A

## Fungsi
Paket enam master prompt untuk menugaskan AI spesialis pada workstream 01–06. Prompt Factory A merancang prompt; bukan menjalankan keenam pekerjaan spesialis.

## Daftar prompt
1. [01 — Project Intake & Planning](01-PROJECT-INTAKE-AND-PLANNING-PROMPT.md)
2. [02 — Requirement Analysis](02-REQUIREMENT-ANALYSIS-PROMPT.md)
3. [03 — System Architecture](03-SYSTEM-ARCHITECTURE-PROMPT.md)
4. [04 — UI/UX Design](04-UI-UX-DESIGN-PROMPT.md)
5. [05 — AI Team & Task Management](05-AI-TEAM-AND-TASK-MANAGEMENT-PROMPT.md)
6. [06 — Prompt Engineering](06-PROMPT-ENGINEERING-PROMPT.md)

## Urutan penggunaan
Project Owner/Master Control Room memulai Prompt 01, menyetujui project brief dan scope, lalu Prompt 02 memvalidasi requirement. Prompt 03 menggunakan requirement tervalidasi untuk rancangan teknis. Prompt 04 menerjemahkan kebutuhan ke UX/UI dan handoff. Prompt 05 sebaiknya dipakai sejak awal sebelum delegasi paralel untuk mengatur peran, task, review dan handover. Prompt 06 membangun standar prompt dan evaluasinya; dapat berjalan paralel setelah kebutuhan prompt jelas.

Urutan 01–04 mengikuti dependensi produk. Prompt 05 dan 06 adalah fungsi pendukung lintas-workstream, bukan fase produk yang harus menunggu Prompt 04 selesai. Jangan melewati approval gate.

## Hubungan antar-workstream
- 01 menetapkan masalah, pengguna, tujuan, scope, prioritas dan definisi sukses.
- 02 menerjemahkan scope menjadi kebutuhan yang dapat diuji.
- 03 menerjemahkan requirement/NFR menjadi desain teknis dan keputusan arsitektur.
- 04 menerjemahkan kebutuhan pengguna menjadi pengalaman dan spesifikasi antarmuka.
- 05 mengatur siapa mengerjakan apa, dependensi, review, dan perpindahan konteks.
- 06 menetapkan cara membuat, menguji, mengevaluasi, dan memelihara prompt AI.

## Instruksi bagi AI spesialis
Baca AI-START-HERE.md, dokumen docs/ relevan, dan handover terbaru. Periksa artefak yang ada. Kerjakan hanya scope prompt. Tandai fakta, asumsi, risiko, keputusan dan pertanyaan. Utamakan Android/browser dan format terbuka. Jangan masukkan secrets/data pribadi ke repository. Jangan menyatakan selesai tanpa artefak, pemeriksaan dan bukti. Simpan hasil pada path yang tepat dan lakukan handover.

## Status
Draft untuk review Master Control Room. File tersedia tidak berarti prompt telah disetujui atau workstream spesialis sudah dijalankan. Jangan lanjut ke Prompt Factory B sebelum persetujuan Master Control Room.

## Quality checklist
- [ ] Keenam prompt tersedia dan dapat dibuka.
- [ ] Setiap prompt memiliki identitas, tujuan, konteks, referensi repository, scope, batasan, input, prosedur, output, format, acceptance criteria, QA, review, GitHub dan handover.
- [ ] Tidak ada konflik peran/tanggung jawab.
- [ ] Dependensi antar-workstream jelas.
- [ ] Lintas platform dan Android-first.
- [ ] File dibaca ulang dari GitHub setelah commit.
- [ ] Master Control Room memberi review dan approval.
