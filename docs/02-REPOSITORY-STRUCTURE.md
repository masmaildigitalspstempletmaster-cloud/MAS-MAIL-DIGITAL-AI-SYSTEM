02 — REPOSITORY STRUCTURE

Status: STRUKTUR RESMI
Last Updated: 2026-12-27

1. Prinsip

GitHub adalah sumber kebenaran versi dokumen, prompt, kode, dan riwayat perubahan.

Struktur repository harus:

- Mudah dipahami.
- Mudah dikelola melalui browser dan Android.
- Tidak menghasilkan file duplikat.
- Mempertahankan tautan dan path yang sudah digunakan.
- Mendukung pekerjaan lintas AI.

2. Struktur Repository Resmi

/
├── README.md
├── AI-START-HERE.md
├── PROJECT-QUALITY-CHECKLIST.md
├── docs/
│   ├── 00-OPERATING-CHARTER.md
│   ├── 01-WORKFLOW-AND-CHAT-RULES.md
│   ├── 02-REPOSITORY-STRUCTURE.md
│   ├── 03-QUALITY-GATES-AND-HANDOVER.md
│   ├── 04-ROADMAP-AND-STATUS.md
│   ├── 05-TOOL-ECOSYSTEM.md
│   └── decisions/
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
├── examples/
└── handover/
    └── PROJECT-HANDOVER-2026-12-26.md

Diagram menunjukkan struktur kanonis. Periksa repository sebelum mengasumsikan folder opsional sudah memiliki file.

3. Keputusan Penempatan prompts/

KEPUTUSAN MASTER CONTROL ROOM: seluruh prompt spesialis 01–12 tetap ditempatkan langsung di dalam folder "prompts/".

Tidak dibuat subfolder:

- "prompt-factory-a/"
- "prompt-factory-b/"
- "specialist/"

Alasan keputusan:

1. Struktur datar sudah digunakan dan seluruh prompt telah memiliki path.
2. Tautan relatif di "prompts/README.md" sudah mengacu pada lokasi tersebut.
3. Tidak ada manfaat operasional mendesak dari pemindahan.
4. Pemindahan berpotensi menyebabkan tautan rusak dan pekerjaan tambahan.
5. Struktur datar lebih mudah dicari, disalin, dan dikelola melalui Android.

Prompt Factory A dan B merupakan kelompok berdasarkan asal pembuatan dan workstream, bukan kebutuhan direktori terpisah.

4. Aturan Penempatan

Lokasi| Isi
"docs/"| Piagam, kebijakan, SOP sistem, standar, roadmap, keputusan
"docs/decisions/"| Catatan keputusan penting ADR/DCR
"prompts/"| Katalog dan 12 prompt induk spesialis
"templates/"| Template kosong untuk proyek baru
"checklists/"| Checklist operasional dan quality gates
"examples/"| Contoh penerapan yang aman dan telah disanitasi
"handover/"| Handover dan konteks perpindahan AI

Hasil kerja spesialis ditempatkan sesuai jenis artefaknya, bukan dicampur dengan prompt induk.

Kode aplikasi proyek tertentu sebaiknya berada pada repository proyek tersebut, kecuali Project Owner memutuskan lain.

5. Penamaan File

- Gunakan nomor urut untuk dokumen inti.
- Gunakan huruf kecil dan tanda hubung untuk file baru.
- Hindari nama seperti "final-final-fix2".
- Gunakan tanggal "YYYY-MM-DD" bila diperlukan.
- Utamakan riwayat Git daripada membuat salinan versi berulang.
- Jangan mengganti path yang sudah direferensikan tanpa memperbarui tautannya.

6. Alur Perubahan Repository

1. Periksa file dan path saat ini.
2. Pastikan tidak ada pekerjaan duplikat atau perubahan bersamaan.
3. Buat perubahan terfokus.
4. Periksa isi, tautan relatif, dan status.
5. Commit dengan pesan yang jelas.
6. Perbarui roadmap dan handover jika status atau keputusan berubah.
7. Pastikan backup terpisah tersedia dan uji pemulihannya.

7. Keamanan

Jangan menyimpan password, API key, token, private key, data pribadi, data pelanggan, atau rahasia bisnis di repository publik.

Jika secret terlanjur terunggah, lakukan revoke atau rotasi kredensial. Menghapusnya dari versi terbaru saja tidak cukup.

8. Perubahan Struktur

Perubahan struktur harus memiliki:

- Alasan perubahan.
- Analisis dampak terhadap tautan.
- Rencana migrasi.
- Persetujuan Project Owner.

Catat keputusan berdampak lintas proyek di "docs/decisions/".

---

AKHIR DOKUMEN REPOSITORY STRUCTURE
