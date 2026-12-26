# 05 — TOOL ECOSYSTEM

## Prinsip
Alat dipilih berdasarkan kebutuhan, biaya, kemudahan Android, keamanan, dan risiko ketergantungan. Daftar ini adalah opsi, bukan kewajiban.

| Kebutuhan | Opsi alat | Catatan pemilihan |
|---|---|---|
| AI assistant | ChatGPT, Gemini, Claude | Pilih berdasarkan kualitas tugas, biaya, dan akses |
| Source control | GitHub | Simpan kode, dokumen, issue, dan riwayat |
| Backup dokumen | Google Drive atau penyimpanan lain | Pisahkan dari repository utama |
| Backend/database | Supabase, Google Sheets, Apps Script | Sesuaikan skala dan kebutuhan data |
| Hosting | GitHub Pages, Google Sites, Vercel, Cloudflare, Hostinger | Pilih sesuai jenis aplikasi dan domain |
| UI/UX | Figma | Desain dan prototipe |
| Diagram | diagrams.net | Arsitektur, alur, ERD |
| API testing | Postman | Uji endpoint |
| Email | Brevo atau layanan lain | Perhatikan deliverability dan privasi |
| Analytics | Google Analytics | Analitik produk; bukan AI assistant |
| Monitoring | Sentry atau layanan setara | Pelacakan error bila diperlukan |
| Password/secrets | Bitwarden dan secret manager layanan | Jangan taruh kredensial di GitHub |

## Android-first
- Utamakan aplikasi resmi atau browser mobile.
- Berikan langkah yang menyebut nama menu/tombol secara eksplisit.
- Hindari menganggap pengguna memiliki terminal atau komputer.
- Jika tugas memang membutuhkan desktop, jelaskan alasan dan sediakan alternatif paling ringan.
- Periksa ulang antarmuka karena nama menu dapat berubah.

## Ketahanan terhadap kuota/platform
- Simpan prompt, spesifikasi, keputusan, dan status di repository.
- Buat handover setelah fase penting.
- Hindari menyimpan konteks penting hanya dalam satu chat.
- Gunakan format terbuka seperti Markdown, CSV, JSON, dan diagram yang dapat diekspor.
- Jangan menaruh data rahasia dalam prompt lintas platform.
