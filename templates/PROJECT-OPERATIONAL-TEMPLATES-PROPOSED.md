# PAKET TEMPLATE OPERASIONAL PROYEK

> **Status: PROPOSED** — paket template WS07 untuk ditinjau MCR dan Project Owner. Gunakan salinan template yang relevan; jangan mengisi atau mengubah dokumen sumber ini untuk setiap task.

- **Sistem:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM
- **Workstream:** WS07 — Documentation & Knowledge Management
- **Versi:** v1.0
- **Tanggal:** 2026-12-27
- **Path usulan:** `templates/PROJECT-OPERATIONAL-TEMPLATES.md`
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner

---

## 1. Cara menggunakan paket

1. Buka template yang dibutuhkan.
2. Salin bagian template ke file kerja baru atau issue/task yang sesuai.
3. Isi hanya informasi yang diketahui. Tandai yang belum diketahui sebagai `BELUM DIKETAHUI`.
4. Jangan mengarang persetujuan, bukti pengujian, commit, atau status.
5. Simpan hasil di lokasi repository yang ditentukan oleh struktur proyek.
6. Setelah pekerjaan selesai, perbarui status dan handover.

Jangan membuat salinan template ini dengan isi proyek di dalam folder `templates/`. Folder template menyimpan master kosong.

---

## 2. Template Project Brief

# PROJECT BRIEF

- **Nama proyek:**
- **ID proyek:** (isi jika mekanisme ID telah disetujui)
- **Pemilik proyek:**
- **Tanggal dibuat:**
- **Versi brief:**
- **Status:** DRAFT / PROPOSED / APPROVED

### Masalah yang ingin diselesaikan
[Jelaskan masalah dengan bahasa sederhana.]

### Tujuan
[Hasil yang ingin dicapai.]

### Pengguna sasaran
[Siapa yang akan menggunakan produk.]

### Ruang lingkup
**Termasuk:**
- 

**Tidak termasuk:**
- 

### Batasan
- Anggaran:
- Waktu:
- Perangkat/platform:
- Teknologi wajib/terlarang:
- Batasan lain:

### Kriteria keberhasilan
- [ ] 
- [ ] 

### Risiko awal
- Risiko:
- Dampak:
- Mitigasi:

### Keputusan yang dibutuhkan
- Pertanyaan:
- Rekomendasi:
- Approver:

### Persetujuan
- Disiapkan:
- Ditinjau MCR:
- Disetujui Project Owner:
- Tanggal:

---

## 3. Template Task Brief untuk AI Specialist

# AI TASK BRIEF

- **Proyek:**
- **Workstream:**
- **Task:**
- **Prioritas:** LOW / MEDIUM / HIGH / CRITICAL
- **AI/peran pelaksana:**
- **DRI:**
- **Reviewer:**
- **Approver (jika diperlukan):**
- **Status:** READY / IN PROGRESS / BLOCKED / REVIEW / DONE

### Tujuan tugas
[Apa hasil yang harus dihasilkan?]

### Konteks dan sumber kebenaran
- Dokumen yang wajib dibaca:
- Keputusan yang relevan:
- Kondisi repository saat mulai:

### Instruksi pelaksanaan
1. 
2. 
3. 

### Output wajib
| Output | Format | Lokasi penyimpanan |
|---|---|---|
| | | |

### Kriteria penerimaan
- [ ] 
- [ ] 
- [ ] 

### Batas kewenangan
- Boleh dilakukan:
- Tidak boleh dilakukan tanpa persetujuan:

### Bukti yang harus diserahkan
- File/output:
- Hasil pemeriksaan:
- Commit/tautan jika sudah diverifikasi:
- Risiko dan hal belum diuji:

### Handover
- Ringkasan:
- Task berikutnya:
- Keputusan yang dibutuhkan:

---

## 4. Template Risk & Issue Record

# RISK / ISSUE RECORD

- **Judul:**
- **Tanggal ditemukan:**
- **Dilaporkan oleh:**
- **Workstream/task terkait:**
- **Jenis:** RISK / ISSUE / BLOCKER
- **Status:** OPEN / MITIGATING / BLOCKED / RESOLVED / ACCEPTED

### Uraian
[Apa yang terjadi atau berpotensi terjadi?]

### Dampak
- Pengguna:
- Jadwal:
- Biaya:
- Keamanan/data:
- Kualitas:

### Penilaian
- **Kemungkinan:** LOW / MEDIUM / HIGH
- **Dampak:** LOW / MEDIUM / HIGH
- **Prioritas:**

### Rencana tindakan
- Tindakan:
- Penanggung jawab:
- Target:
- Bukti penyelesaian:

### Eskalasi/keputusan
- Keputusan yang dibutuhkan:
- Pemberi keputusan:
- Tanggal keputusan:
- Referensi catatan keputusan:

---

## 5. Template Change Request

# CHANGE REQUEST

- **Judul perubahan:**
- **Tanggal:**
- **Pengusul:**
- **Proyek/workstream:**
- **Status:** DRAFT / PROPOSED / REVIEWED / APPROVED / REJECTED

### Kondisi saat ini
[Apa yang berlaku sekarang?]

### Perubahan yang diminta
[Apa yang ingin diubah?]

### Alasan
[Mengapa perubahan dibutuhkan?]

### Dampak
- Ruang lingkup:
- Jadwal:
- Biaya:
- Arsitektur/teknologi:
- Database/data:
- Keamanan/privasi:
- Dokumentasi/prompt:
- Pengujian/deployment:

### Opsi
1. Opsi:
   - Kelebihan:
   - Kekurangan:
2. Opsi:
   - Kelebihan:
   - Kekurangan:

### Rekomendasi
[Rekomendasi dan alasannya.]

### Persetujuan
- Reviewer:
- Approver:
- Keputusan:
- Tanggal:
- Lokasi decision log:

**Catatan:** jangan melaksanakan perubahan yang mengubah ruang lingkup, biaya, arsitektur, keamanan, atau aturan inti sebelum persetujuan pihak berwenang.

---

## 6. Template Catatan Sesi Kerja

# WORK SESSION NOTE

- **Tanggal/waktu:**
- **Proyek/workstream:**
- **Peserta/AI dan perannya:**
- **Tujuan sesi:**

### Yang dikerjakan
- 

### Hasil
- 

### Pemeriksaan/bukti
- 

### Keputusan
- Disetujui:
- Masih menunggu:

### Masalah dan risiko
- 

### Tindakan berikutnya
| Tindakan | Penanggung jawab | Target | Status |
|---|---|---|---|
| | | | |

### Referensi
- File:
- Issue:
- Commit:
- Handover:

---

## 7. Aturan penggunaan

- Template ini adalah alat bantu, bukan pengganti SOP, decision log resmi, roadmap, atau handover.
- Untuk keputusan resmi, gunakan `templates/DECISION-LOG-TEMPLATE.md` yang sudah tersedia.
- Untuk perpindahan pekerjaan antar-AI, gunakan `templates/HANDOVER-TEMPLATE.md` setelah nama dan lokasi file final diverifikasi.
- Jika struktur folder atau nama file berubah, periksa dan perbarui tautan terkait.
- Semua template dalam dokumen ini masih PROPOSED sampai disetujui.

## 8. Checklist review paket

- [ ] Tidak menduplikasi template resmi yang sudah ada.
- [ ] Setiap template memiliki tujuan yang jelas.
- [ ] Ada ruang untuk status, pemilik, bukti, dan langkah berikutnya.
- [ ] Tidak mendorong AI mengambil keputusan di luar kewenangannya.
- [ ] Dapat disalin dan diisi dari HP Android.
- [ ] Path dan tautan telah diperiksa.
- [ ] Review MCR dan persetujuan Project Owner dicatat.

## 9. Riwayat Perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Draf awal paket template operasional. | PROPOSED |
