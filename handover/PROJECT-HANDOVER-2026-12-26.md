PROJECT HANDOVER

MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM

Dokumen: PROJECT-HANDOVER-2026-12-26.md
Tanggal pembaruan: 2026-12-27
Status: FOUNDATION ESTABLISHED — PROMPT FACTORY A & B SUBSTANTIVE REVIEWS PASSED — OWNER APPROVAL PENDING

---

1. TUJUAN DOKUMEN

Dokumen ini menjadi panduan serah terima resmi bagi AI atau manusia yang melanjutkan proyek MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM.

Tujuannya:

- Mempertahankan konteks proyek ketika berpindah percakapan atau platform AI.
- Mencegah pekerjaan yang sudah selesai dibuat ulang.
- Menunjukkan kondisi repository terbaru.
- Menjelaskan pekerjaan yang masih terbuka.
- Menjaga konsistensi keputusan dan dokumentasi.
- Memberikan instruksi konkret untuk melanjutkan pekerjaan.

Repository adalah sumber kebenaran utama. Ringkasan percakapan tidak menggantikan pemeriksaan file terbaru.

2. IDENTITAS DAN TUJUAN PROYEK

Nama: MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM

Tujuan utama:

Membangun sistem kerja profesional yang dapat digunakan berulang kali untuk mengelola berbagai proyek software dengan bantuan beberapa AI.

Sistem harus memungkinkan Project Owner:

1. Merencanakan dan mengelola proyek software.
2. Menggunakan beberapa AI dengan pembagian tugas jelas.
3. Mengatur kolaborasi AI Architect, Developer, Tester, dan Auditor.
4. Membuat dokumentasi terstruktur.
5. Mengelola kode melalui GitHub dan version control.
6. Mengelola database dan backend.
7. Melakukan testing, audit, dan deployment.
8. Memindahkan pekerjaan antar-AI tanpa kehilangan konteks.
9. Memiliki backup dan prosedur pemulihan.
10. Tidak bergantung pada kuota satu platform AI.

Prinsip utama:

- Dokumentasi sebagai sumber kebenaran.
- GitHub sebagai pusat dokumen, prompt, kode, dan riwayat perubahan.
- Pembagian tugas dan tanggung jawab AI yang jelas.
- Testing dan security audit.
- Backup dan recovery.
- Prosedur pergantian AI dan handover.
- Android-first dan penggunaan browser/mobile.
- Teknologi dipilih berdasarkan kebutuhan proyek, bukan dipaksakan.

3. KONDISI PENGGUNA DAN BATASAN OPERASIONAL

Project Owner menggunakan HP Android sebagai perangkat utama.

Karena itu, setiap instruksi harus:

- Bisa dilakukan melalui aplikasi atau browser Android jika memungkinkan.
- Menyebutkan langkah dan nama menu secara jelas.
- Menghindari kewajiban menggunakan komputer.
- Tidak mewajibkan terminal lokal atau Python tanpa alasan kuat.
- Menyediakan alternatif mobile untuk pekerjaan teknis.
- Mengutamakan proses copy-paste Markdown untuk pengelolaan dokumentasi GitHub.

Project Owner mengutamakan hasil praktis, sistem yang dapat digunakan kembali, dan dokumentasi permanen.

4. REPOSITORY RESMI

Repository:

https://github.com/masmaildigitalspstempletmaster-cloud/MAS-MAIL-DIGITAL-AI-SYSTEM

Nama repository:

"MAS-MAIL-DIGITAL-AI-SYSTEM"

Repository merupakan sumber kebenaran untuk:

- Dokumentasi fondasi.
- Prompt spesialis.
- Template.
- Checklist.
- Handover.
- Roadmap.
- Kode dan riwayat perubahan apabila digunakan dalam proyek.

Catatan keamanan: Repository saat ini bersifat publik. Jangan menyimpan password, API key, token, private key, data pribadi, atau rahasia bisnis di dalamnya.

5. STRUKTUR REPOSITORY DAN DOKUMENTASI

Dokumen utama yang sudah tersedia:

/
├── README.md
├── AI-START-HERE.md
├── docs/
│   ├── 00-OPERATING-CHARTER.md
│   ├── 01-WORKFLOW-AND-CHAT-RULES.md
│   ├── 02-REPOSITORY-STRUCTURE.md
│   ├── 03-QUALITY-GATES-AND-HANDOVER.md
│   ├── 04-ROADMAP-AND-STATUS.md
│   └── 05-TOOL-ECOSYSTEM.md
├── prompts/
│   ├── README.md
│   ├── 01-PROJECT-INTAKE-AND-PLANNING-PROMPT.md
│   ├── 02-REQUIREMENT-ANALYSIS-PROMPT.md
│   ├── 03-SYSTEM-ARCHITECTURE-PROMPT.md
│   ├── 04-UI-UX-DESIGN-PROMPT.md
│   ├── 05-AI-TEAM-AND-TASK-MANAGEMENT-PROMPT.md
│   ├── 06-PROMPT-ENGINEERING-PROMPT.md
│   ├── 07-DOCUMENTATION-AND-KNOWLEDGE-MANAGEMENT-PROMPT.md
│   ├── 08-DEVELOPMENT-AND-GIT-WORKFLOW-PROMPT.md
│   ├── 09-DATABASE-AND-BACKEND-PROMPT.md
│   ├── 10-TESTING-AND-QA-PROMPT.md
│   ├── 11-SECURITY-AND-PRIVACY-AUDIT-PROMPT.md
│   └── 12-DEPLOYMENT-MONITORING-RECOVERY-AND-MAINTENANCE-PROMPT.md
├── templates/
├── checklists/
└── handover/
    └── PROJECT-HANDOVER-2026-12-26.md

Struktur di atas menggambarkan lokasi file inti dan prompt yang telah diperiksa. Periksa repository langsung sebelum mengasumsikan seluruh folder atau file opsional sudah tersedia.

Isu struktur repository:

"docs/02-REPOSITORY-STRUCTURE.md" masih mengusulkan subfolder:

- "prompts/prompt-factory-a/"
- "prompts/prompt-factory-b/"
- "prompts/specialist/"

Namun, seluruh prompt 01–12 saat ini berada langsung di folder "prompts/".

Perbedaan ini belum diputuskan. Jangan memindahkan file atau mengubah struktur tanpa keputusan Master Control Room/Project Owner.

6. HIERARKI DAN PEMBAGIAN PERAN

Hierarki resmi:

PROJECT OWNER → MASTER CONTROL ROOM → AI SPECIALISTS

Project Owner

Memegang keputusan final:

- Tujuan dan prioritas.
- Persetujuan dokumen dan standar.
- Keputusan teknologi dan biaya.
- Akses akun dan keamanan.
- Persetujuan tindakan berisiko.
- Go/No-Go deployment.

Master Control Room (MCR)

Bertanggung jawab:

- Menjaga roadmap dan status.
- Mengatur urutan pekerjaan.
- Memeriksa hasil AI spesialis.
- Menjaga konsistensi dokumentasi.
- Mengidentifikasi konflik dan duplikasi.
- Menentukan kesiapan tahap berikutnya.
- Memberikan rekomendasi persetujuan kepada Project Owner.

Prompt Factory A

Membuat enam prompt spesialis Workstream 01–06.

Prompt Factory A tidak menjalankan pekerjaan spesialis dan tidak memberikan persetujuan final.

Prompt Factory B

Membuat enam prompt spesialis Workstream 07–12.

Prompt Factory B tidak menjalankan pekerjaan spesialis dan tidak memberikan persetujuan final.

AI Specialists

Menjalankan pekerjaan berdasarkan prompt yang telah diperiksa dan disetujui.

Masing-masing spesialis harus menghasilkan deliverable, bukti pemeriksaan, dan handover.

7. STATUS PROMPT FACTORY A

Workstream 01–06

Pekerjaan| Status
Enam prompt spesialis dibuat| SELESAI
Revisi Prompt Factory A| SELESAI
README Prompt Factory A| SELESAI
Audit substansi MCR| LULUS
Pemeriksaan file GitHub| SELESAI
Persetujuan final Project Owner| MENUNGGU

Hasil pemeriksaan MCR pada 2026-12-27:

Enam prompt dan README Prompt Factory A telah diperiksa. Hasil audit substansi dinyatakan lulus dan layak disetujui.

Namun:

- Persetujuan final Project Owner belum tercatat sebagai "APPROVED".
- Header enam prompt A masih perlu disinkronkan setelah keputusan final.
- Jangan mengubah header sebelum persetujuan diberikan.

Status resmi: LULUS AUDIT SUBSTANSI MCR — MENUNGGU PERSETUJUAN FINAL PROJECT OWNER.

8. STATUS PROMPT FACTORY B

Workstream 07–12

Prompt Factory B dikerjakan menggunakan Google Gemini sebagai AI berbeda dari Master Control Room.

Enam prompt yang dibuat:

1. "prompts/07-DOCUMENTATION-AND-KNOWLEDGE-MANAGEMENT-PROMPT.md"
2. "prompts/08-DEVELOPMENT-AND-GIT-WORKFLOW-PROMPT.md"
3. "prompts/09-DATABASE-AND-BACKEND-PROMPT.md"
4. "prompts/10-TESTING-AND-QA-PROMPT.md"
5. "prompts/11-SECURITY-AND-PRIVACY-AUDIT-PROMPT.md"
6. "prompts/12-DEPLOYMENT-MONITORING-RECOVERY-AND-MAINTENANCE-PROMPT.md"

README:

"prompts/README.md"

Hasil audit Master Control Room

Tanggal audit: 2026-12-27.

- Enam file prompt berhasil dibaca dari GitHub.
- README berhasil diperiksa.
- Struktur 20 bagian diperiksa.
- Hierarki kewenangan konsisten.
- Batas tanggung jawab antar-workstream memadai.
- Independensi Workstream 10 dan 11 terjaga.
- Pemilihan teknologi tidak dipaksakan.
- Android-first dan portabilitas lintas AI memadai.
- Aturan keamanan dan larangan menyimpan secret di repository diperiksa.

Hasil: Enam prompt lulus review substansi Master Control Room.

Temuan administratif:

1. README perlu memperbarui status Prompt Factory B setelah upload dan audit.
2. Penjelasan keselarasan standar 20 bagian perlu diperjelas.
3. Roadmap dan handover perlu disinkronkan.
4. Perbedaan struktur folder dengan "docs/02-REPOSITORY-STRUCTURE.md" masih menunggu keputusan.

Status resmi: LULUS REVIEW SUBSTANSI MCR — MENUNGGU PERSETUJUAN FINAL PROJECT OWNER DAN SINKRONISASI DOKUMENTASI.

9. STATUS KESELURUHAN WORKSTREAM

No.| Workstream| Status
01| Project Intake & Planning| BELUM DIMULAI
02| Requirement Analysis| BELUM DIMULAI
03| System Architecture| BELUM DIMULAI
04| UI/UX Design| BELUM DIMULAI
05| AI Team & Task Management| BELUM DIMULAI
06| Prompt Engineering| BELUM DIMULAI
07| Documentation & Knowledge Management| BELUM DIMULAI
08| Development & Git Workflow| BELUM DIMULAI
09| Database & Backend| BELUM DIMULAI
10| Testing & Quality Assurance| BELUM DIMULAI
11| Security & Privacy Audit| BELUM DIMULAI
12| Deployment, Monitoring, Recovery & Maintenance| BELUM DIMULAI

Penting: Prompt spesialis sudah dibuat, tetapi SOP, template, checklist, dan dokumen operasional masing-masing workstream belum dikerjakan.

10. ISU TERBUKA

ID| Isu| Status
OPEN-01| Persetujuan final Prompt Factory A oleh Project Owner| MENUNGGU
OPEN-02| Persetujuan final Prompt Factory B oleh Project Owner| MENUNGGU
OPEN-03| Penyelarasan struktur folder "prompts/" dengan "docs/02"| MENUNGGU KEPUTUSAN
OPEN-04| Sinkronisasi header enam prompt A setelah persetujuan| MENUNGGU
OPEN-05| Verifikasi backup kedua di penyimpanan terpisah| BELUM DIVERIFIKASI
OPEN-06| Sinkronisasi README, roadmap, dan handover setelah audit B| MENUNGGU UPLOAD REVISI

Jangan menyatakan isu terbuka selesai tanpa bukti.

11. EKOSISTEM TOOLS

Alat yang dapat digunakan sesuai kebutuhan proyek:

Kebutuhan| Tools
AI| ChatGPT, Gemini, Claude
Repository| GitHub
Backup| Google Drive
Backend/database| Supabase, Google Sheets, Google Apps Script
Hosting| GitHub Pages, Google Sites, Hostinger, Vercel, Cloudflare
Email| Brevo
Analytics| Google Analytics
Desain| Figma
Diagram| diagrams.net
API testing| Postman
Monitoring| Sentry
Password management| Bitwarden

Tidak semua alat wajib digunakan pada setiap proyek.

Pemilihan alat harus mempertimbangkan kebutuhan, biaya, keamanan, kemampuan mobile, dan risiko ketergantungan vendor.

12. ATURAN KERJA WAJIB UNTUK AI BERIKUTNYA

Sebelum bekerja:

1. Baca "README.md".
2. Baca "AI-START-HERE.md".
3. Baca dokumen fondasi "docs/00" sampai "docs/05".
4. Baca "prompts/README.md".
5. Baca dokumen handover terbaru.
6. Baca roadmap terbaru.
7. Periksa repository dan file yang sudah tersedia.
8. Identifikasi status, dependensi, serta pekerjaan yang belum selesai.

Selama bekerja:

- Jangan mengulang pekerjaan yang sudah selesai.
- Jangan membuat file duplikat.
- Jangan mengubah dokumen fondasi tanpa izin.
- Jangan mengambil alih tanggung jawab workstream lain.
- Jangan menyatakan pekerjaan selesai tanpa bukti.
- Jangan menyatakan audit substansi sebagai persetujuan final.
- Jangan mengklaim upload jika hanya menyiapkan teks.
- Utamakan instruksi praktis yang dapat dilakukan melalui Android.
- Jangan menyimpan rahasia atau data pribadi di repository publik.

Jika AI tidak dapat membaca repository, minta Project Owner memberikan file yang diperlukan dan nyatakan keterbatasan tersebut secara jujur.

13. TAHAPAN SELANJUTNYA

Tahap 1 — Sinkronisasi dan Persetujuan Prompt Factory

- Periksa README terbaru.
- Periksa roadmap terbaru.
- Periksa handover terbaru.
- Project Owner menetapkan persetujuan final Prompt Factory A.
- Project Owner menetapkan persetujuan final Prompt Factory B.
- Catat keputusan resmi di repository.
- Sinkronkan header prompt A jika telah disetujui.

Tahap 2 — Penyelesaian Struktur Repository dan Backup

- Tentukan struktur final folder prompts.
- Selaraskan "docs/02-REPOSITORY-STRUCTURE.md".
- Verifikasi backup kedua di Google Drive atau penyimpanan terpisah.
- Dokumentasikan lokasi, tanggal, cakupan, dan hasil uji pemulihan.

Tahap 3 — Pembangunan Dokumen Spesialis

Setelah persetujuan dan fondasi status selesai:

- Gunakan prompt spesialis yang sudah disetujui.
- Bangun SOP, template, checklist, dan contoh.
- Kerjakan secara bertahap sesuai dependensi.
- Periksa setiap deliverable sebelum melanjutkan.

Tahap 4 — Pilot Project

- Pilih satu proyek nyata dengan risiko terkendali.
- Terapkan sistem.
- Evaluasi kolaborasi AI.
- Uji handover, dokumentasi, dan version control.
- Catat kekurangan dan lakukan perbaikan.

Tahap 5 — Audit dan Rilis

- Audit kelengkapan 12 workstream.
- Audit dokumentasi dan konsistensi.
- Audit keamanan.
- Verifikasi backup dan recovery.
- Uji prosedur pergantian AI.
- Persiapkan standar operasional final.

14. INSTRUKSI PEMBUKA UNTUK AI DI AKUN LAIN

Gunakan instruksi berikut saat memulai percakapan baru:

Saya sedang melanjutkan proyek MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM.

Repository sumber kebenaran:

https://github.com/masmaildigitalspstempletmaster-cloud/MAS-MAIL-DIGITAL-AI-SYSTEM

Bertindaklah sebagai AI sesuai peran yang diberikan.

Sebelum bekerja, baca dokumentasi fondasi, roadmap, prompt directory, dan handover terbaru di repository.

Periksa file yang sudah tersedia dan jangan mengulang pekerjaan yang selesai.

Saya menggunakan HP Android sebagai perangkat utama. Utamakan metode browser dan aplikasi mobile. Jangan mewajibkan komputer, terminal lokal, atau Python jika tidak benar-benar diperlukan.

Jangan membuat file duplikat. Jangan mengubah dokumen fondasi tanpa izin. Jangan mengklaim upload, pengujian, atau persetujuan tanpa bukti.

Laporkan temuan awal, status, dependensi, dan satu langkah kerja paling tepat sebelum memulai tugas baru.

15. CATATAN PERUBAHAN HANDOVER

Tanggal| Perubahan
2026-12-26| Handover awal disiapkan.
2026-12-27| Status Prompt Factory A diperbarui setelah revisi dan audit Master Control Room.
2026-12-27| Roadmap dan prosedur kelanjutan proyek diperbarui.
2026-12-27| Prompt Factory B selesai dibuat menggunakan AI berbeda.
2026-12-27| Enam prompt B dan README diunggah ke GitHub.
2026-12-27| Audit substansi Prompt Factory B oleh Master Control Room dinyatakan lulus.
2026-12-27| Koreksi README serta sinkronisasi roadmap dan handover disiapkan.

---

AKHIR DOKUMEN HANDOVER

Dokumen ini wajib diperiksa dan diperbarui setiap kali terjadi perubahan fase penting, perpindahan AI, perubahan keputusan, atau perubahan status persetujuan proyek.
