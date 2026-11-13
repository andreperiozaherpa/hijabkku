# projectmem - hijabkku

_Last updated: 2026-11-11_

## Project purpose
Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

## Recent issues
- [DONE] #legacy_fa7c Legacy issue: fixing interface RBAC (fixed)
- [DONE] #legacy_f1f3 Legacy issue: fix xendit payment (fixed)
- [DONE] #legacy_e187 Legacy issue: fix sesi (fixed)
- [DONE] #legacy_b157 Legacy issue: fix double data pada sesi kasir (fixed)
- [DONE] #legacy_82c4 Legacy issue: update landing page dan bug fixing pada penjualan serta pickup transaksi (fixed)
- [DONE] #legacy_7cb0 Legacy issue: fix all (fixed)
- [DONE] #legacy_5e42 Legacy issue: update landing page dan bug fixing pada penjualan serta pickup transaksi (fixed)
- [DONE] #legacy_46ec Legacy issue: fixing spinner loading when go back (fixed)
- [DONE] #legacy_3e80 Legacy issue: fix sesi (fixed)
- [DONE] #legacy_3d26 Legacy issue: fix xendit payment (fixed)
- ...and 2 older fixed issues not shown (`pjm search`, or `get_issue(issue_id)` via MCP)

## Decisions
- No decisions logged yet.

## Notes
- tambahkan permission revisi_penjualan ke rbac seeder dan routes
- perbolehkan revisi harga ecer ke grosir barang yang sama
- penambahan fitur hitung uang kembalian
- penmbahan fitur produck detail
- penambahan fitur transfer kerekening
- penambahan perbaikan fitur pada laporan penjualan
- penambahan perbaikan fitur pada laporan penjualan
- penambahan perbaikan fitur pada laporan penjualan

## Key files
- `database/seeders/RBACSeeder.php`
- `routes/web.php`
- `tests/Feature/RevisiPenjualanTest.php`
- `app/Http/Controllers/RevisiPenjualanController.php`
- `.claude/skills/lerd/SKILL.md`
- `.cursor/rules/lerd.mdc`
- `.gemini/settings.json`
- `.github/copilot-instructions.md`
- `.junie/guidelines.md`
- `.lerd.yaml`
- `AGENTS.md`
- `GEMINI.md`
- `app/Http/Controllers/SesiKasirController.php`
- `app/Http/Controllers/SystemSettingController.php`
- `app/Http/Controllers/TransaksiController.php`
- `app/Http/Controllers/UserController.php`
- `app/Http/Middleware/Role.php`
- `app/Models/Pembayaran.php`
- `app/Models/Role.php`
- `app/Models/SesiKasir.php`

## Open questions
- None logged yet.
