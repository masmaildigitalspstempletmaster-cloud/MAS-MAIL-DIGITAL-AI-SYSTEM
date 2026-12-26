# 02 — REPOSITORY STRUCTURE

Struktur yang disarankan:

```text
/
├── README.md
├── AI-START-HERE.md
├── docs/
│   ├── 00-OPERATING-CHARTER.md
│   ├── 01-WORKFLOW-AND-CHAT-RULES.md
│   ├── 02-REPOSITORY-STRUCTURE.md
│   ├── 03-QUALITY-GATES-AND-HANDOVER.md
│   ├── 04-ROADMAP-AND-STATUS.md
│   ├── 05-TOOL-ECOSYSTEM.md
│   └── decisions/
├── prompts/
│   ├── prompt-factory-a/
│   ├── prompt-factory-b/
│   └── specialist/
├── templates/
├── checklists/
├── examples/
└── handover/
```

## Aturan penempatan
- `docs/`: kebijakan, SOP, standar, keputusan, dan dokumentasi sistem.
- `docs/decisions/`: catatan keputusan arsitektur/tata kelola (ADR).
- `prompts/`: prompt yang sudah direview dan disetujui.
- `templates/`: template kosong yang dapat disalin untuk proyek baru.
- `checklists/`: pemeriksaan operasional dan kualitas.
- `examples/`: contoh yang aman dan tidak memuat rahasia/data pribadi.
- `handover/`: status proyek dan catatan perpindahan konteks antar-AI.

## Penamaan file
- Gunakan angka urut untuk dokumen inti.
- Gunakan huruf kecil dan tanda hubung untuk nama file.
- Hindari nama seperti `final-final-fix2`.
- Untuk versi dokumen penting, utamakan riwayat Git; jangan menggandakan file tanpa alasan.
- Catat tanggal dengan format `YYYY-MM-DD` bila tanggal diperlukan.

## Alur perubahan
1. Periksa file saat ini.
2. Buat perubahan kecil dan terfokus.
3. Periksa isi dan tautan.
4. Simpan dengan pesan commit yang menjelaskan maksud.
5. Catat perubahan besar pada decision log.
6. Pastikan backup tersedia untuk artefak penting.
