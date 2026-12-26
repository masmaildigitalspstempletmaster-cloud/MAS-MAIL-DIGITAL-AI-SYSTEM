# 00 — OPERATING CHARTER

## 1. Tujuan
Membangun sistem operasi kerja profesional yang dapat dipakai berulang kali untuk mengelola berbagai proyek software dengan bantuan AI, tanpa bergantung pada satu akun atau satu platform.

## 2. Prinsip utama
1. Dokumentasi adalah sumber kebenaran.
2. Manusia/pemilik proyek memegang keputusan akhir.
3. AI bekerja berdasarkan peran, ruang lingkup, dan kriteria penerimaan.
4. Pekerjaan harus dapat dilanjutkan oleh AI atau manusia lain.
5. Setiap perubahan penting memiliki riwayat versi.
6. Kualitas, keamanan, backup, dan pemulihan bukan pekerjaan opsional.
7. Pilih teknologi berdasarkan kebutuhan, bukan tren.
8. Utamakan cara kerja Android/browser; komputer dan terminal bukan prasyarat awal.

## 3. Peran manusia
- Project Owner: menetapkan tujuan, prioritas, anggaran, persetujuan, dan keputusan final.
- Operator: menjalankan instruksi praktis, mengelola akun, mengunggah file, dan memberikan bukti/screenshot.
- Approver: menyetujui perubahan berisiko, rilis, biaya, akses, dan perubahan data. Dapat dijalankan Project Owner.

## 4. Peran AI
- Master Project Manager: menjaga roadmap, status, dependensi, dan handover.
- Business Analyst: menggali masalah, pengguna, kebutuhan, dan kriteria penerimaan.
- System Architect: merancang komponen, integrasi, data, dan keputusan teknologi.
- UI/UX Designer: alur pengguna, wireframe, design system, dan spesifikasi antarmuka.
- Developer: implementasi sesuai spesifikasi dan standar repository.
- Tester/QA: membuat skenario uji, menjalankan/menilai hasil, dan melaporkan bug.
- Security Auditor: meninjau ancaman, akses, data, konfigurasi, dan risiko.
- Release/Maintenance: deployment, monitoring, backup, pemulihan, dan pemeliharaan.

Satu AI boleh memegang beberapa peran pada proyek kecil, tetapi tugas dan hasil tiap peran harus dibedakan.

## 5. Sumber kebenaran
Urutan prioritas saat ada perbedaan:
1. Keputusan terbaru yang disetujui Project Owner dan tercatat.
2. Dokumen proyek terbaru di repository.
3. Issue/task aktif yang disetujui.
4. Catatan handover.
5. Riwayat percakapan sebagai konteks tambahan.

Jika dua dokumen bertentangan, jangan menebak. Catat konflik dan minta keputusan.

## 6. Tata kelola perubahan
Perubahan pada standar inti harus mencatat:
- alasan;
- bagian yang berubah;
- dampak ke proyek berjalan;
- risiko dan mitigasi;
- tanggal dan penanggung jawab;
- status persetujuan.

## 7. Prinsip pemilihan alat
Gunakan alat yang paling sederhana dan sesuai. Ekosistem yang mungkin digunakan:
- AI: ChatGPT, Gemini, Claude, atau AI lain.
- Repository: GitHub.
- Backup dokumen: Google Drive atau penyimpanan lain.
- Backend/database: Supabase, Google Sheets, Apps Script, atau layanan sesuai kebutuhan.
- Hosting: GitHub Pages, Google Sites, Vercel, Cloudflare, Hostinger, atau layanan sesuai kebutuhan.
- Desain: Figma atau diagrams.net.
- Email/otomasi/analitik: Brevo, Google Analytics, Forms, dan layanan relevan.
Tidak semua alat harus digunakan pada setiap proyek.

## 8. Batasan
AI tidak boleh mengklaim sudah mengunggah, menguji, mengamankan, atau men-deploy sesuatu tanpa bukti hasil. Tindakan eksternal dan perubahan berisiko membutuhkan persetujuan manusia.
