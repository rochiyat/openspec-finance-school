# Runbook Deploy: Perbaikan PPDB dan Handoff PPDB → KSS

Dokumen ini mencakup semua perubahan PPDB (poin 1–8) karena env, migrasi dan urutan deploy-nya saling bergantung. Semua migrasi aman dijalankan lebih dari sekali.

Poin 8 (skema biaya pengumuman kelulusan, migration 005) datang belakangan: bila poin 1–7 sudah ter-deploy, cukup jalankan baris 005 di §4, lalu langkah 7–8 di §5.

## 1. Branch dan urutan merge

Branch di tiap repo bertumpuk; merge dari atas ke bawah (atau set base PR ke branch sebelumnya).

| Repo | Urutan branch |
|---|---|
| `iqrolife-backend` | `fix/ppdb-access-control` → `fix/ppdb-password-setup` → `fix/ppdb-status-rules` → `feat/ppdb-server-pricing` → `feat/ppdb-kss-handoff` → `fix/users-activation-link` |
| `iqrolife` | `fix/ppdb-access-control` → `fix/ppdb-password-setup` → `fix/ppdb-status-rules` → `feat/ppdb-server-pricing` → `feat/ppdb-kss-handoff` → `fix/users-activation-link` |
| `iqrolife-notification-service` | `fix/ppdb-access-control` → `fix/ppdb-password-setup` → `fix/users-activation-link` |
| `kss-backend` | `feat/ppdb-enrollment-intake` |
| `kss-frontend` | `feat/ppdb-class-mappings` |
| `iqrolife-backend` (poin 8) | `feat/ppdb-fee-schedules` (rochiyat/iqrolife-backend#28), setelah branch poin 1–7 |
| `iqrolife` (poin 8) | `feat/ppdb-fee-schedules` (rochiyat/iqrolife#69), setelah branch poin 1–7 |
| `iqrolife-backend`, `iqrolife` (poin 8, rincian biaya) | `feat/ppdb-fee-breakdown` di kedua repo; migrasinya ikut di 005 |
| `iqrolife-backend`, `iqrolife` (poin 9, jadwal pengumuman) | `feat/ppdb-announcement-schedule` (rochiyat/iqrolife-backend#32, rochiyat/iqrolife#71); backend dulu, migrasi 006 dijalankan CI deploy |
| ERP (root) | `docker-compose.yml` dan `.env.production.example` (belum di-commit, ada perubahan lain di file yang sama); OpenSpec di `feat/ppdb-kss-enrollment-handoff-spec` |

## 2. Sebelum deploy

1. **Cabut token GitHub yang tertanam di URL remote** `iqrolife-notification-service` dan `kss-backend` (Settings → Developer settings → Tokens), lalu ganti remote ke SSH.
2. **Cek akun non-parent yang tidak dikenal** (endpoint register sebelumnya menerima `role` bebas):
   ```sql
   -- db_iqrolife
   SELECT id, email, role, created_at FROM users WHERE role <> 'parent' ORDER BY created_at DESC;
   ```
3. **Cek status lama di luar aturan baru** (staff tetap bisa memindahkannya, parent tidak bisa mengedit formulir sampai diperbaiki):
   ```sql
   -- db_iqrolife
   SELECT 'registrations' AS tbl, status, COUNT(*) FROM registrations
   WHERE status NOT IN ('pending','reviewed','approved','rejected') GROUP BY status
   UNION ALL
   SELECT 'formulir_pendaftaran', status, COUNT(*) FROM formulir_pendaftaran
   WHERE status NOT IN ('pending','submitted','edit_required','reviewed','accepted','rejected') GROUP BY status;
   ```

## 3. Secret dan env

Isi di `.env` root (dibaca docker-compose). Buat nilai baru dengan `openssl rand -hex 32`; jangan pakai ulang `iqrolife.id`.

| Variabel root `.env` | Dipakai oleh | Wajib |
|---|---|---|
| `NOTIFICATION_API_KEY` | `iqrolife-notif` (`NOTIFICATION_API_KEY`), `iqrolife-web` (`EMAIL_SERVICE_API_KEY`), `iqrolife-backend` (`NOTIFICATION_API_KEY`) | Ya — `docker compose` berhenti bila kosong |
| `PPDB_INTEGRATION_API_KEY` | `kss-backend` (`PPDB_INTEGRATION_API_KEY`), `iqrolife-backend` (`KSS_INTEGRATION_API_KEY`) | Tidak — kosong berarti handoff ke KSS mati (lihat §7) |

Nilai tetap yang sudah ada di `docker-compose.yml` untuk `iqrolife-backend`: `NOTIFICATION_SERVICE_URL=http://iqrolife-notif:3000`, `APP_URL=https://iqrolife.id`, `KSS_API_URL=http://kss-backend:3000/api`.

Untuk menjalankan di luar docker, contoh nilai ada di `.env.example` masing-masing repo.

## 4. Migrasi database

### 4.1 Otomatis lewat CI deploy (db_iqrolife, sejak 2026-12-06)

Deploy CI (`deploy iqrolife-backend sha-…` → `~/erp/scripts/ci-deploy.sh`) menjalankan migrasi SQL db_iqrolife dari image baru **sebelum** container diganti:

```bash
IQROLIFE_BACKEND_TAG=sha-… docker compose run -T --rm --no-deps iqrolife-backend node api/migrate-sql.cjs
```

- Runner (rochiyat/iqrolife-backend#30) menerapkan `src/migrations/NNN_*.sql` yang belum tercatat, urut nama, di bawah advisory lock, lalu mencatat masing-masing di tabel `schema_migrations` (`name`, `checksum`, `applied_at`).
- Satu file gagal → runner berhenti (file berikutnya tidak dijalankan), deploy dibatalkan, container lama tetap jalan. Cek `~/erp/logs/ci-deploy.log`, perbaiki, lalu deploy ulang.
- Image sebelum #30 belum punya `api/migrate-sql.cjs`; langkah ini dilewati (log: "migrasi dilewati").
- Rollback otomatis (image baru tidak sehat) **tidak** membatalkan migrasi: migrasi harus additive dan aman dijalankan ulang.
- File yang sudah tercatat lalu diubah tidak dijalankan ulang; runner hanya memberi WARNING. Perubahan skema baru = file bernomor baru.
- Produksi sudah di-baseline 2026-12-06 dengan 002–005 (`--mark-applied`; 002 tidak bisa dijalankan ulang di skema hasil `sequelize.sync()`).

Cek status atau catat migrasi yang dijalankan manual (dari VPS, `~/erp`; `docker exec` butuh container yang sudah memakai image #30):

```bash
docker exec iqrolife-backend node api/migrate-sql.cjs --status
docker exec iqrolife-backend node api/migrate-sql.cjs --mark-applied 006
docker exec iqrolife-db psql -U postgres -d db_iqrolife -c "SELECT name, applied_at FROM schema_migrations ORDER BY name"
```

Backup script sebelum patch: `~/erp/scripts/ci-deploy.sh.bak-iqrolife-migrations-20261206-150931`.

### 4.2 Manual (cadangan, dan db_kss)

Perintah di bawah tetap berlaku bila deploy tidak lewat CI (mis. `docker compose up -d --build`). Setelah menjalankan file db_iqrolife secara manual, catat dengan `--mark-applied` agar CI tidak menjalankannya lagi.
Jalankan sebelum container baru dinyalakan.
Ganti `-U postgres` dengan nilai `POSTGRES_USER` bila di `.env` root diubah.

```bash
# db_iqrolife — harga & kupon (poin 6), lalu tabel handoff (poin 7)
docker exec -i iqrolife-db psql -v ON_ERROR_STOP=1 -U postgres -d db_iqrolife < iqrolife-backend/src/migrations/003_add_registration_pricing.sql
docker exec -i iqrolife-db psql -v ON_ERROR_STOP=1 -U postgres -d db_iqrolife < iqrolife-backend/src/migrations/004_add_kss_handoffs.sql

# db_iqrolife — skema biaya & snapshot pengumuman kelulusan (poin 8).
# WAJIB sebelum backend poin 8 naik: model Formulir membaca kolom acceptance_offer,
# acceptance_note dan accepted_at, jadi tanpa migrasi ini semua query formulir error.
docker exec -i iqrolife-db psql -v ON_ERROR_STOP=1 -U postgres -d db_iqrolife < iqrolife-backend/src/migrations/005_add_fee_schedules.sql

# db_kss — tabel intake dan pemetaan kelas (juga dicatat di tabel migrations TypeORM)
docker exec -i iqrolife-db psql -v ON_ERROR_STOP=1 -U postgres -d db_kss < kss-backend/sql/1800000000022-create-ppdb-integration-tables.sql
```

Setelah notification service baru menyala, masukkan template email `account-setup` dan `account-activation`:

```bash
docker exec iqrolife-notif npm run seed
```

## 5. Urutan deploy

`iqrolife-notif`, `iqrolife-backend` dan `iqrolife-web` harus naik bersamaan: key notifikasi berubah di ketiganya sekaligus.

1. Migrasi §4 (kecuali seed).
2. `docker compose up -d --build iqrolife-notif iqrolife-backend iqrolife-web` lalu seed template.
3. `docker compose up -d --build kss-backend kss-frontend`.
4. Login KSS sebagai superadmin → menu **Pemetaan Kelas PPDB** → petakan setiap level PPDB (mis. `KSS A`, `KSS B`, `KSS C`) untuk tahun ajaran berjalan. Nama tahun ajaran di KSS harus sama persis dengan PPDB (mis. `2026/2027`).
5. Isi `PPDB_INTEGRATION_API_KEY`, lalu `docker compose up -d kss-backend iqrolife-backend`.
6. **Backfill:** di PPDB → Formulir Review, klik **Kirim ke KSS** pada setiap formulir berstatus *Diterima* yang bertanda "Belum dikirim ke KSS".
7. **Poin 8:** pastikan migrasi 005 sudah jalan (lewat CI deploy otomatis, §4.1), lalu `docker compose up -d --build iqrolife-backend` disusul `iqrolife-web` (backend dulu: web baru memanggil endpoint skema biaya).
8. Login PPDB sebagai superadmin/staff → **Pengaturan → Skema Biaya** → buat skema KB dan KSS untuk tahun ajaran pendaftaran (mis. `2027/2028`), isi **rincian biaya** (mis. uang investasi pendidikan + SPP Juli) dan termin sesuai timeline. Sampai skema dibuat, formulir program itu **tidak bisa diterima**.
   Rekening dan WA di pengumuman diambil dari Settings `ppdb_bank_name`, `ppdb_bank_account`, `ppdb_bank_holder`, `ppdb_whatsapp` (sudah diisi migrasi 005).
9. **Poin 9 (jadwal pengumuman):** setelah backend #32 dan web #71 ter-deploy, buka **Tahun Ajaran → Edit** tahun pendaftaran dan isi *Waktu buka* / *Waktu tutup*. Sebelum waktu buka, staf boleh menekan **Lolos Seleksi**: orang tua tetap melihat "Direview" + jadwal, dan pengiriman ke KSS (link aktivasi orang tua) ditahan lalu dikirim otomatis ≤5 menit setelah waktu buka. Setelah waktu tutup surat disembunyikan; info pembayaran tetap tampil sampai termin terakhir.

## 6. Verifikasi setelah deploy

- [ ] Akun parent tidak bisa me-review/menghapus registrasi (403) dan tidak bisa membuka formulir anak lain (404).
- [ ] `POST /api/emails/send` tanpa login → 401.
- [ ] "Lupa password" mengirim email dari backend; respons tidak berisi token.
- [ ] Admin membuat user dari registrasi `approved` → orang tua menerima email *Aktivasi Akun Dashboard Iqrolife* (tanpa password).
- [ ] Superadmin menambah user di halaman **Users** → user menerima email *Aktivasi Akun Dashboard Iqrolife* berisi link buat password; akun non-superadmin mendapat 403 di `/api/users`.
- [ ] Form pendaftaran menampilkan biaya dari Settings dan potongan kupon yang benar; kupon tidak valid menampilkan alasannya.
- [ ] Menerima formulir yang sudah direview → pesan "…sudah dikirim ke KSS (NIS …)", siswa dan orang tua muncul di KSS, orang tua menerima link aktivasi KSS.
- [ ] Level tanpa pemetaan → formulir tetap diterima, status KSS "Gagal dikirim ke KSS" dengan alasan `PPDB_CLASS_MAPPING_MISSING`; setelah dipetakan, **Kirim ulang ke KSS** berhasil.
- [ ] Migrasi 005: formulir lama berstatus *Diterima* punya `acceptance_offer` hasil backfill:
  ```sql
  -- db_iqrolife, harus 0
  SELECT COUNT(*) FROM formulir_pendaftaran WHERE status = 'accepted' AND acceptance_offer IS NULL;
  ```
- [ ] Menerima formulir tanpa skema default untuk tahun ajaran & programnya → ditolak dengan pesan "Belum ada skema biaya default …".
- [ ] Setelah skema dibuat, dialog **Lolos Seleksi** memilih skema default otomatis; orang tua melihat nominal dan termin yang sama di dashboard.
- [ ] Pengumuman menampilkan "Biaya yang dibayarkan terdiri dari" dengan rincian dan total yang sama dengan skema.
- [ ] Poin 9: sebelum waktu buka, akun orang tua melihat kartu "Pengumuman Hasil Seleksi … mulai <waktu>" dan status "Direview"; formulir yang diterima berstatus KSS "Belum dikirim". Setelah waktu buka (≤5 menit), status KSS menjadi terkirim dan surat penerimaan tampil.
- [ ] Mengedit skema biaya tidak mengubah pengumuman formulir yang sudah diterima; tombol **Info biaya** mengganti skema satu anak.

## 7. Rollback

- **Matikan handoff ke KSS saja:** kosongkan `PPDB_INTEGRATION_API_KEY` dan restart `kss-backend` + `iqrolife-backend`. Penerimaan formulir tetap jalan; handoff tercatat gagal dengan alasan dan bisa dikirim ulang nanti.
- **Kembalikan aplikasi:** deploy ulang image sebelumnya. Untuk poin 8, kembalikan backend dan web bersamaan; web lama memakai template hardcode dan mengabaikan `acceptance_offer`. Kolom dan tabel baru (`original_amount`, `discount_amount`, `expected_amount`, `ppdb_kss_handoffs`, `ppdb_enrollments`, `ppdb_class_mappings`, `ppdb_fee_schedules` (termasuk `breakdown`), `acceptance_offer`, `acceptance_note`, `accepted_at`) tidak mengganggu versi lama dan boleh dibiarkan.
- **Catatan:** token reset password kini disimpan sebagai hash; link reset yang dibuat sebelum deploy tidak berlaku lagi (maks. 1 jam).
