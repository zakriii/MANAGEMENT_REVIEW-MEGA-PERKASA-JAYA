# Backup Dashboard Progress Performance — Full Package

Paket ini dibuat sebagai cadangan lengkap agar pengembangan dashboard bisa dilanjutkan meskipun chat reset atau dipindahkan ke AI/developer lain.

## Source of Truth
File utama final saat ini:

- `source/index.html`
- `dashboard_progress_performance_FINAL_ACCESS_READY.html`

Keduanya adalah salinan dari versi terakhir: **Dashboard Progress Performance — Access Ready + Brand Upload Fixed**.

## Status versi terakhir
Dashboard sudah memiliki:

1. Desain dashboard final dengan KPI, S-Curve, Man Power, Material, Action Plan, Cash Management, EPC Area, detail drawer, dan panel tampilan.
2. Upload logo + edit nama project/perusahaan + edit tagline.
3. Auto theme dari warna dominan logo.
4. Meeting Mode: Weekly Meeting dan Management Review.
5. Project Access Ready:
   - login demo lokal,
   - project selector,
   - PIN project sebelum edit,
   - persistent login/session lokal,
   - persistent PIN sementara,
   - footer project/status panel.
6. Data per project sudah dipisahkan secara lokal agar Sarana Olahraga dan Booster MNK tidak saling menimpa.
7. Struktur siap dikoneksikan ke Supabase.

## Catatan penting
- Jangan langsung mengganti desain utama.
- Upgrade berikutnya harus fokus pada aktivasi Supabase online.
- Data dummy/final saat ini harus diperlakukan sebagai **seed/template awal**, bukan sumber data utama ketika Supabase sudah aktif.
- Untuk GitHub Pages, gunakan hanya anon/publishable key Supabase. Jangan pernah menaruh service_role key di HTML/JavaScript frontend.

## Urutan lanjut yang disarankan
1. Upload `source/index.html` ke GitHub repository.
2. Buat table Supabase memakai SQL di folder `supabase/`.
3. Isi Supabase URL dan anon key di konfigurasi HTML.
4. Aktifkan load/save online.
5. Tes login, project access, save data, audit log, dan backup snapshot.
