# CHECKLIST REVIEW DAN KUALITAS DOKUMENTASI

> **Status: PROPOSED** — checklist ini merupakan usulan WS07. Belum menjadi quality gate wajib sampai ditinjau MCR dan disetujui Project Owner.

- **Sistem:** MAS MAIL DIGITAL — AI PROJECT MANAGEMENT SYSTEM
- **Workstream:** WS07 — Documentation & Knowledge Management
- **Versi:** v1.0
- **Tanggal:** 2026-12-27
- **Path usulan:** `checklists/DOCUMENTATION-QUALITY-CHECKLIST.md`
- **Reviewer:** Master Control Room (MCR)
- **Approver:** Project Owner

---

## 1. Cara menggunakan

- Salin checklist ini untuk setiap dokumen yang akan direview.
- Pilih bagian yang sesuai dengan jenis dokumen.
- Tandai `LULUS`, `GAGAL`, atau `TIDAK RELEVAN`.
- Setiap item gagal harus memiliki catatan tindakan.
- Jangan menyatakan dokumen lulus jika pemeriksaan penting belum dilakukan.
- Simpan hasil checklist sebagai bukti review sesuai struktur repository yang disetujui.

**Identitas review**
- Dokumen:
- Path:
- Versi:
- Status dokumen:
- Reviewer:
- Tanggal:
- Perangkat pemeriksaan: Android / Desktop / lainnya
- Hasil akhir: PASS / PASS WITH ACTIONS / FAIL / NOT TESTED

## 2. Pemeriksaan isi dan kelengkapan

- [ ] Judul menjelaskan isi dokumen.
- [ ] Tujuan dokumen jelas.
- [ ] Target pembaca/pengguna jelas.
- [ ] Status dokumen dicantumkan.
- [ ] Versi dan tanggal dicantumkan jika relevan.
- [ ] Penanggung jawab, reviewer, dan approver jelas jika relevan.
- [ ] Istilah teknis dijelaskan saat pertama digunakan.
- [ ] Tidak ada bagian kosong yang seolah-olah sudah selesai.
- [ ] Tidak ada klaim tanpa bukti.
- [ ] Batasan dan hal yang belum diuji dicatat.
- [ ] Keputusan yang belum disetujui ditandai sebagai usulan.

## 3. Konsistensi dan sumber kebenaran

- [ ] Tidak bertentangan dengan keputusan Project Owner yang tercatat.
- [ ] Tidak bertentangan dengan Operating Charter.
- [ ] Sesuai dengan SOP dan quality gate terkait.
- [ ] Nama file dan path sesuai repository aktual.
- [ ] Status dokumen tidak disamakan dengan status workstream.
- [ ] Referensi ke dokumen lain masih relevan.
- [ ] Tidak membuat aturan baru tanpa otorisasi.

## 4. Markdown dan keterbacaan Android

- [ ] Heading tersusun berurutan dan mudah dipindai.
- [ ] Tabel tidak terlalu lebar untuk layar HP; gunakan daftar bila lebih mudah dibaca.
- [ ] Daftar dan penomoran konsisten.
- [ ] Blok kode ditutup dengan benar.
- [ ] Backtick dan tautan Markdown berpasangan.
- [ ] Tidak ada baris yang terpotong karena format rusak.
- [ ] Preview GitHub mobile diperiksa.
- [ ] Dokumen tetap dapat dipahami tanpa warna atau format khusus.

## 5. Link, path, dan repository

- [ ] File benar-benar ditemukan pada path yang disebut.
- [ ] Nama file cocok dengan tautan.
- [ ] Tautan internal mengarah ke lokasi yang benar.
- [ ] Folder tujuan memang ada atau dibuat secara sengaja.
- [ ] Tidak ada file duplikat yang membingungkan.
- [ ] Tidak ada file penting yang dihapus tanpa persetujuan.
- [ ] Commit diperiksa setelah upload.
- [ ] Status upload dinyatakan berdasarkan bukti.

## 6. Keamanan dan privasi

- [ ] Tidak ada password, API key, token, atau secret.
- [ ] Tidak ada data pribadi/pelanggan yang tidak diperlukan.
- [ ] Contoh konfigurasi menggunakan placeholder aman.
- [ ] Izin akses dan lokasi penyimpanan sesuai.
- [ ] Informasi sensitif tidak disalin ke handover atau prompt publik.
- [ ] Risiko keamanan yang relevan dicatat dan dieskalasikan.

## 7. Pengujian khusus berdasarkan jenis dokumen

### SOP
- [ ] Langkah dapat diikuti secara berurutan.
- [ ] Peran dan kewenangan jelas.
- [ ] Kondisi mulai/selesai jelas.
- [ ] Pengecualian dan eskalasi dijelaskan.
- [ ] Diuji melalui simulasi atau penggunaan nyata, atau dinyatakan BELUM DIUJI.

### Template
- [ ] Petunjuk pengisian jelas.
- [ ] Placeholder mudah dikenali.
- [ ] Tidak memuat data proyek contoh yang disangka data nyata.
- [ ] Hasil salinan dapat diisi tanpa mengubah master.

### Knowledge Base / indeks
- [ ] Lokasi file diverifikasi.
- [ ] Dokumen yang tidak ditemukan ditandai.
- [ ] Peta sesuai struktur repository terbaru.
- [ ] AI baru dapat menemukan sumber utama dengan petunjuk yang tersedia.

### Handover
- [ ] Ringkasan dan status akurat.
- [ ] File dan path sumber dicantumkan.
- [ ] Keputusan yang disetujui dipisahkan dari usulan.
- [ ] Tes, bukti, risiko, dan pekerjaan terbuka dicatat.
- [ ] Task berikutnya memiliki instruksi yang jelas.

## 8. Catatan temuan dan tindakan

| No. | Temuan | Tingkat | Tindakan | Pemilik | Status |
|---|---|---|---|---|---|
| 1 | | LOW / MEDIUM / HIGH / CRITICAL | | | OPEN / CLOSED |

## 9. Keputusan review

- **Hasil:** PASS / PASS WITH ACTIONS / FAIL / NOT TESTED
- **Alasan:**
- **Perbaikan wajib:**
- **Batasan yang diterima:**
- **Reviewer:**
- **Tanggal:**
- **Persetujuan Project Owner (jika diperlukan):**

## 10. Batasan

Checklist ini tidak menggantikan pengujian teknis aplikasi, QA fungsional, security audit, atau verifikasi backup/restore. Pemeriksaan dokumen hanya membuktikan hal-hal yang benar-benar diperiksa.

## 11. Riwayat Perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| v1.0 | 2026-12-27 | Draf awal checklist kualitas dokumentasi. | PROPOSED |
