# 02 — REPOSITORY STRUCTURE

**Status:** STRUKTUR RESMI  
**Last Updated:** 2026-12-27 (revisi usulan sinkronisasi WS07)

## 1. Prinsip

GitHub adalah sumber kebenaran versi dokumen, prompt, kode, dan riwayat perubahan.

Struktur repository harus:
- Mudah dipahami.
- Mudah dikelola melalui browser dan Android.
- Tidak menghasilkan file duplikat.
- Mempertahankan tautan dan path yang sudah digunakan.
- Mendukung pekerjaan lintas AI.

## 2. Struktur Repository Aktual dan Kanonis

Struktur di bawah menggabungkan struktur dasar yang sudah ditetapkan dengan file WS07 yang telah ditemukan di GitHub. Baris berlabel **aktual** menunjukkan file yang telah diperiksa pada 2026-12-27.

```text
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
│   ├── 06-sop-dokumentasi-dan-knowledge-management.md
│   ├── 07-peta-knowledge-base-dan-indeks-dokumen.md
│   ├── 08-standar-versioning-changelog-dan-pencatatan-perubahan-PROPOSED.md
│   ├── 09-glosarium-dan-standar-penamaan-PROPOSED.md
│   └── decisions/                         # folder belum terverifikasi
├── prompts/
│   ├── README.md
│   └── [12 prompt spesialis bernomor 01–12]
├── templates/
│   ├── AI-TASK-TEMPLATE.md
│   ├── DECISION-LOG-TEMPLATE.md
│   ├── PROJECT-INTAKE-TEMPLATE.md
│   ├── 09-template-handover-lintas-ai-PROPOSED.md
│   └── PROJECT-OPERATIONAL-TEMPLATES-PROPOSED.md
├── checklists/
│   └── DOCUMENTATION-QUALITY-CHECKLIST-PROPOSED.md
├── examples/                               # folder belum terverifikasi
└── handover/
    └── PROJECT-HANDOVER-2026-12-26.md
```

**Catatan:** struktur di atas adalah snapshot pemeriksaan. Periksa GitHub sebelum mengasumsikan suatu file masih berada di path yang sama. Folder kosong tidak selalu terlihat di Git.

## 3. Keputusan Penempatan prompts/

KEPUTUSAN MASTER CONTROL ROOM: seluruh prompt spesialis 01–12 tetap ditempatkan langsung di dalam folder `prompts/`.

Tidak dibuat subfolder:
- `prompt-factory-a/`
- `prompt-factory-b/`
- `specialist/`

Alasan:
1. Struktur datar sudah digunakan dan seluruh prompt telah memiliki path.
2. Tautan relatif di `prompts/README.md` mengacu pada lokasi tersebut.
3. Tidak ada manfaat operasional mendesak dari pemindahan.
4. Pemindahan berpotensi menyebabkan tautan rusak dan pekerjaan tambahan.
5. Struktur datar lebih mudah dicari dan dikelola melalui Android.

Prompt Factory A dan B merupakan kelompok berdasarkan asal pembuatan dan workstream, bukan kebutuhan direktori terpisah.

## 4. Aturan Penempatan

| Lokasi | Isi |
|---|---|
| `docs/` | Piagam, kebijakan, SOP sistem, standar, roadmap, keputusan, indeks |
| `docs/decisions/` | Catatan keputusan penting ADR/DCR; folder belum terverifikasi |
| `prompts/` | Katalog dan 12 prompt induk spesialis |
| `templates/` | Template kosong untuk proyek baru dan handover |
| `checklists/` | Checklist operasional dan quality gates |
| `examples/` | Contoh penerapan aman yang telah disanitasi |
| `handover/` | Handover dan konteks perpindahan AI |

Hasil kerja spesialis ditempatkan sesuai jenis artefaknya, bukan dicampur dengan prompt induk.

Kode aplikasi proyek tertentu sebaiknya berada pada repository proyek tersebut, kecuali Project Owner memutuskan lain.

## 5. Penamaan File

- Gunakan nomor urut untuk dokumen inti yang memang telah memiliki urutan resmi.
- Untuk file baru, gunakan huruf kecil dan tanda hubung jika sesuai dengan konvensi file di folder terkait.
- Hindari nama seperti `final-final-fix2`.
- Gunakan tanggal `YYYY-MM-DD` bila diperlukan.
- Utamakan riwayat Git daripada membuat salinan versi berulang.
- Jangan mengganti path yang sudah direferensikan tanpa memperbarui tautannya.
- Akhiran `-PROPOSED` pada beberapa file WS07 dipertahankan untuk saat ini sebagai penanda draf; jangan menghapus atau mengganti nama sebelum audit tautan dan keputusan penamaan.

## 6. Alur Perubahan Repository

1. Periksa file dan path saat ini.
2. Pastikan tidak ada pekerjaan duplikat atau perubahan bersamaan.
3. Buat perubahan terfokus.
4. Periksa isi, tautan relatif, dan status.
5. Commit dengan pesan yang jelas.
6. Perbarui roadmap dan handover jika status atau keputusan berubah.
7. Pastikan backup terpisah tersedia dan uji pemulihannya.

## 7. Keamanan

Jangan menyimpan password, API key, token, private key, data pribadi, data pelanggan, atau rahasia bisnis di repository publik.

Jika secret terlanjur terunggah, lakukan revoke atau rotasi kredensial. Menghapusnya dari versi terbaru saja tidak cukup.

## 8. Perubahan Struktur

Perubahan struktur harus memiliki:
- Alasan perubahan.
- Analisis dampak terhadap tautan.
- Rencana migrasi.
- Persetujuan Project Owner.

Catat keputusan berdampak lintas proyek di `docs/decisions/` setelah folder dan proses pencatatannya tersedia.

## 9. Catatan Status WS07

Pada pemeriksaan 2026-12-27, tujuh kelompok deliverable WS07 telah memiliki draf yang diunggah. Statusnya tetap **PROPOSED** dan menunggu audit MCR serta persetujuan Project Owner. Keberadaan file tidak otomatis menjadikannya standar yang berlaku.

Dokumen WS07 yang ditemukan:
- `docs/06-sop-dokumentasi-dan-knowledge-management.md`
- `docs/07-peta-knowledge-base-dan-indeks-dokumen.md`
- `docs/08-standar-versioning-changelog-dan-pencatatan-perubahan-PROPOSED.md`
- `docs/09-glosarium-dan-standar-penamaan-PROPOSED.md`
- `templates/09-template-handover-lintas-ai-PROPOSED.md`
- `templates/PROJECT-OPERATIONAL-TEMPLATES-PROPOSED.md`
- `checklists/DOCUMENTATION-QUALITY-CHECKLIST-PROPOSED.md`

## 10. Riwayat Perubahan

| Tanggal | Perubahan | Status |
|---|---|---|
| 2026-12-27 | Struktur folder dan keputusan penempatan prompt datar dipertahankan. | STRUKTUR RESMI |
| 2026-12-27 | Penambahan inventaris file WS07 dan penanda folder yang belum terverifikasi. | PROPOSED — menunggu persetujuan Project Owner |

---

**Akhir dokumen — Repository Structure**
