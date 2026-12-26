# 01 — WORKFLOW & CHAT RULES

## 1. Siklus hidup proyek
1. Intake: catat masalah, tujuan, pemilik, pengguna, batasan, dan definisi sukses.
2. Planning: pecah pekerjaan menjadi fase, deliverable, prioritas, dan risiko.
3. Requirement: dokumentasikan kebutuhan fungsional/nonfungsional dan acceptance criteria.
4. Architecture: tetapkan komponen, integrasi, aliran data, keamanan, dan keputusan teknologi.
5. UX/UI: rancang user flow, wireframe, komponen, dan spesifikasi visual.
6. Build: implementasikan per task kecil dengan version control.
7. QA: uji alur normal, batas, kegagalan, kompatibilitas, dan regresi.
8. Security: audit akses, secrets, validasi input, data, dependency, dan konfigurasi.
9. Release: siapkan deployment, backup, rollback, dan persetujuan.
10. Maintenance: monitoring, penanganan insiden, perbaikan, dan evaluasi.

## 2. Aturan awal setiap chat AI spesialis
AI wajib:
- membaca `AI-START-HERE.md`;
- membaca dokumen relevan dan status terbaru;
- memeriksa apakah artefak sudah ada;
- menyatakan peran dan ruang lingkup;
- mengusulkan satu hasil kerja yang jelas;
- tidak mengulang pekerjaan yang sudah selesai.

## 3. Aturan selama bekerja
- Pecah tugas besar menjadi langkah kecil.
- Jangan mencampur keputusan yang belum disetujui dengan keputusan final.
- Tandai asumsi, pertanyaan terbuka, risiko, dan dependensi.
- Gunakan nama file dan struktur repository yang konsisten.
- Hindari perubahan besar tanpa rencana dan persetujuan.
- Jangan memasukkan rahasia ke prompt, issue, commit, atau dokumen publik.

## 4. Aturan akhir setiap chat
Wajib memberikan:
1. Ringkasan hasil.
2. Daftar file dibuat/diubah beserta path.
3. Pemeriksaan/validasi yang dilakukan dan hasilnya.
4. Hal yang belum selesai atau belum diverifikasi.
5. Keputusan yang diperlukan dari Project Owner.
6. Langkah berikutnya yang paling tepat.
7. Handover singkat untuk AI berikutnya.

## 5. Master Control Room
Percakapan Master Control Room bertanggung jawab pada:
- tata kelola, roadmap, prioritas, status, dan koordinasi;
- pemeriksaan hasil dari chat spesialis;
- menjaga konsistensi semua dokumen;
- menghindari duplikasi dan konflik;
- memutuskan kesiapan untuk fase berikutnya berdasarkan bukti.

Master Control Room tidak otomatis mengambil alih desain teknis atau coding mendalam jika ada chat spesialis yang ditugaskan.

## 6. Prompt Factory
Dua ruang kerja pembuat prompt direncanakan:
- Prompt Factory A: membuat prompt spesialis untuk workstream 01–06.
- Prompt Factory B: membuat prompt spesialis untuk workstream 07–12.

Keduanya membuat prompt, bukan menjalankan pekerjaan spesialis. Prompt harus direview Master Control Room sebelum dipakai.

## 7. Prinsip komunikasi
Jawaban harus praktis, ringkas, bertahap, dan dapat dijalankan melalui Android. Jangan memberi banyak langkah sekaligus jika fondasi sebelumnya belum dipahami. Jangan menyatakan fase selesai sebelum deliverable tersimpan dan diperiksa.
