# Soreang Smart Service (S3) — Desain MVP & Arsitektur

> Dokumen acuan pengembangan. Dibaca bersama `CLAUDE.md` (konvensi kode) dan
> `DEPLOYMENT.md` (deploy). Terakhir disepakati: 2026-07-28.

## 1. Keputusan besar: single-kecamatan, bukan multi-tenant

Desain awal multi-tenant (tabel `instansi`, `instansi_id` di semua tabel core,
tenant resolution via subdomain) **dibatalkan**. Target nyata platform ini adalah
**satu Kecamatan Soreang** — kompleksitas multi-tenant (global scope, tenant
resolution middleware, scoping per-user) tidak sebanding dengan kebutuhannya.

Konsekuensi:

- Tabel `instansi` dan `wilayah` dihapus (beserta `WilayahSyncService`,
  `SyncWilayahJob`, command `wilayah:sync`, dan modul CRUD instansi).
- Kolom `instansi_id` dihapus dari `users`, `settings`, `pemohon`, `tiket`,
  `tiket_counters`.
- Role `petugas-instansi` → `petugas`.
- Master data kelurahan/desa dalam kecamatan disimpan di tabel baru `kelurahan`
  (diisi via seeder, ~7 baris).

## 2. Scope MVP

Tiga fitur, satu backbone: semuanya hanyalah cara berinteraksi dengan entitas
`tiket`. **Smart Complaint** dan **Persuratan** adalah jalur *masuk* tiket;
**Smart Citizen** adalah jalur *baca* tiket.

| Fitur | Ringkas | Login? |
|---|---|---|
| Smart Complaint (pengaduan) | Warga lapor → tiket → petugas proses → WA notif | Tidak — frictionless total |
| Persuratan | Warga ajukan surat → verifikasi → PDF surat resmi | Tidak — tapi **OTP WA wajib saat submit** |
| Smart Citizen (cek status) | Timeline status tiket by nomor tiket + NIK | Tidak (guest) / login untuk riwayat lengkap |

**Dipotong dari MVP (eksplisit):** Dukcapil NIK lookup (validasi 16 digit saja),
REST API mobile, template gallery landing page, enkripsi NIK at-rest (backlog —
sementara: mask di UI).

**Masuk MVP selain 3 fitur inti:** notifikasi WA (adapter + queue), login OTP
warga (registrasi **implisit** — tidak ada halaman register, lihat §3), konten
landing (berita ✅, jadwal pelayanan ✅, agenda, galeri), halaman admin "Profil
Website" (via tabel `settings` yang sudah ada).

**Definisi selesai:** warga bisa mengadu, mengajukan surat, dan cek status tanpa
harus datang ke kantor; petugas memproses semua dari satu antrian tiket; setiap
perubahan status tercatat di `status_log`, terlihat oleh warga, dan ternotifikasi
via WA.

## 3. Model identitas: NIK sebagai benang merah

- `pemohon` = data warga: `nik` **unique**, `user_id` **nullable** → `users`.
- **Tidak ada halaman register.** Registrasi terjadi **implisit**: setiap form
  publik (pengaduan, persuratan, fitur berikutnya) memuat **blok identitas**
  yang sama — NIK, nama, no. WA, kelurahan, alamat — dan saat submit sistem
  melakukan find-or-create `pemohon` by NIK. NIK baru → `pemohon` baru (itulah
  registrasinya, tanpa warga merasa "mendaftar"); NIK lama → tiket baru
  menempel ke `pemohon` yang sama. **Satu identitas, banyak pintu masuk** —
  warga yang pertama kali pakai persuratan lalu kemudian mengadu (atau
  sebaliknya) otomatis punya satu riwayat utuh.
- Pengaduan: **tanpa login & tanpa OTP** (frictionless total, boleh anonim —
  risiko NIK palsu rendah, paling buruk laporan sampah).
- Persuratan: **tanpa login, tapi OTP WA wajib saat submit** (surat = dokumen
  legal atas nama seseorang → kepemilikan nomor WA harus terbukti). Lolos OTP
  sekaligus menandai nomor WA **terverifikasi** = registrasi penuh.
- Login (§4) hanya untuk **melihat data**: riwayat & status semua tiket,
  download surat jadi. Login bukan syarat submit apa pun.
- **Auto-fill hanya setelah identitas terbukti** (session login, atau lolos
  OTP). Form publik tidak boleh menampilkan data tersimpan hanya karena sebuah
  NIK diketik — itu celah panen data pribadi (siapa pun bisa mengetik NIK orang
  lain). MVP: pengunjung tanpa session isi blok identitas manual; data tetap
  tersambung by NIK di belakang layar. Auto-fill-setelah-OTP-di-tempat =
  enhancement fase berikutnya.

Prinsip: **NIK adalah identifier, bukan otentikasi.** NIK tidak rahasia — tidak
boleh ada endpoint yang membuka data hanya bermodal NIK. Selalu dipasangkan
dengan faktor kedua: OTP (login) atau nomor tiket (cek status guest).

## 4. Autentikasi

### Warga — passwordless OTP (halaman login di landing)

```
Input NIK → lookup pemohon → kirim OTP 6 digit ke WA terdaftar (tampil ter-mask)
→ input OTP (exp 5 menit, maks 5 percobaan) → login (remember ~30 hari)
```

- Tidak ada password untuk warga (`users.password` nullable). Tidak ada flow
  "lupa password".
- **Tidak ada form registrasi** — registrasi implisit via form fitur (§3).
  Record `users` (role `warga`) dibuat/di-link ke `pemohon` ber-NIK sama saat
  OTP pertama kali lolos — baik dari submit persuratan maupun dari login
  pertama. Riwayat pengaduan guest ber-NIK sama otomatis muncul.
- **Aturan ganti nomor WA (anti-pembajakan riwayat)**: jika `pemohon` sudah
  punya nomor WA **terverifikasi** dan submission baru memakai nomor berbeda,
  OTP dikirim ke **nomor lama yang tersimpan** (tampil ter-mask), bukan nomor
  baru di form — lolos = kepemilikan terbukti, nomor baru boleh menggantikan.
  Nomor lama tak aktif → verifikasi manual oleh petugas (bukan self-service).
  Jika nomor tersimpan **belum pernah terverifikasi** (sisa pengaduan guest),
  OTP ke nomor yang baru diinput dan last-write-wins.
- **Pengaman wajib**: cooldown resend 60 detik; throttle per NIK dan per IP;
  respons "OTP terkirim" identik untuk NIK terdaftar/tidak (anti-enumeration);
  OTP di-hash di cache (bukan tabel, TTL 5 menit).

### Admin/Petugas — email + password (tidak berubah)

Halaman login admin yang sekarang tetap. Satu tabel `users` untuk semua role;
warga tidak punya password sehingga tak bisa lewat form admin.

Trade-off yang diterima: WA gateway = single point of failure untuk login warga
(admin tidak terdampak). Driver `log` menjaga dev/testing tetap lancar.

## 5. Flow per fitur

### 5.1 Smart Complaint (pengaduan)

```
WARGA (guest / login)                      PETUGAS
1. Form pengaduan (landing)
   kategori, judul, lokasi, deskripsi,
   tanggal kejadian, is_anonim, lampiran
2. Submit ─→ [TRANSAKSI: pemohon
   firstOrCreate + pengaduan + counter      3. Antrian tiket → buka detail
   + tiket + status_log]                    4. Update status (guard transisi:
   ←─ WA: nomor tiket                          baru→diproses/ditolak,
                                               diproses→selesai/ditolak)
   ←─ WA: tiap perubahan status ───────────────┘  + catatan → status_log
5. Cek status kapan pun (lihat 5.2)
```

- `is_anonim`: identitas tetap tersimpan (untuk akuntabilitas), tapi ada flag di
  `pengaduan` → UI petugas menyembunyikan/mask identitas pelapor.
- `tanggal_kejadian` dan `jenis_laporan` adalah **kolom** di `pengaduan`, bukan
  di-embed ke string deskripsi.

### 5.2 Smart Citizen (cek status)

Dua jalur, seragam untuk semua jenis tiket (jenis terbaca dari `detail_type`):

- **Guest** (landing): input **nomor tiket + NIK** (dua-duanya wajib — nomor
  tiket berurutan, mudah ditebak; NIK jadi faktor kedua) → tampilan ringkas:
  status + timeline `status_log`.
- **Login**: halaman "Tiket Saya" → semua tiket miliknya (pengaduan + surat),
  detail lengkap, lampiran, download surat jadi.

### 5.3 Persuratan

```
WARGA (tanpa login — OTP saat submit)      PETUGAS
1. Pilih jenis surat
2. Form: blok identitas (§3) + field
   dinamis (jenis_surat.fields JSON),
   termasuk upload lampiran syarat jika
   jenis surat mewajibkan (field "file")
3. Verifikasi OTP WA (kode 6 digit)
4. Submit ─→ [TRANSAKSI: pemohon
   find-or-create + pengajuan_surat
   + counter + tiket + status_log]          5. Antrian → verifikasi berkas
   ←─ WA: nomor tiket                       6a. Tolak + catatan ─→ WA
   (bisa lihat preview draft surat)         6b. Proses → status diproses
                                            7. Generate PDF: auto-fill template
                                               + nomor surat resmi → review
                                            8. Selesai → PDF tersimpan (media)
   ←─ WA: surat siap ──────────────────────────┘
9. Download PDF (login / cek status)
```

- **Semua jenis surat aktif terbuka untuk diajukan** oleh siapa pun — gerbang
  kontrol ada di verifikasi petugas (**mengajukan ≠ menerbitkan**), persis
  loket kecamatan: siapa pun boleh ambil formulir, tidak semua permohonan
  dikabulkan. Kecamatan menonaktifkan jenis yang belum dilayani via
  `jenis_surat.is_active`.
- **Syarat lampiran wajib per-jenis, bukan global** — tidak semua surat butuh
  pengantar RT/RW. Dimodelkan sebagai field `{"type": "file"}` di `fields`
  JSON masing-masing jenis (lihat §6).

- **PDF final di-generate saat petugas menyetujui, bukan saat submit.** Nomor
  surat resmi hanya terbit untuk pengajuan yang lolos verifikasi — pengajuan
  ditolak tidak "membakar" nomor arsip. Warga melihat *preview* (render
  on-demand, tidak disimpan).
- Template: 1 blade view per jenis surat
  (`resources/views/surat/templates/{kode}.blade.php`) + template generik
  fallback. Render PDF: `barryvdh/laravel-dompdf`.
- Seeder: 8–10 jenis surat umum kecamatan (domisili, SKTM, pengantar KTP/KK,
  keterangan usaha, belum menikah, dst.) lengkap dengan definisi `fields`.
- `nomor_surat` di `pengajuan_surat` (nullable unique), penomoran per tahun via
  `surat_counters` (terpisah dari nomor tiket).

### 5.4 Notifikasi WA

- Interface `WhatsAppNotifier`, dua driver: `log` (dev/test) dan satu gateway
  HTTP (Fonnte/Watzap/Wablas sejenis — cukup `Http` client, tanpa dependency
  baru). Pilihan driver + kredensial dari tabel `settings`, bukan `.env`.
- Trigger: pembuatan tiket + setiap `TiketService::updateStatus()` →
  dispatch queued job `->afterCommit()` (jangan kirim WA untuk transaksi yang
  belum ter-commit). Worker: cron `queue:work --stop-when-empty` (sudah ada).
- Semua pengiriman dicatat di tabel `notifikasi_wa` (audit + debugging
  deliverability).
- Isi pesan selalu menyertakan nomor tiket + link cek status → WA warga menjadi
  "arsip" nomor tiketnya.

## 6. Skema database final

### Master data

- `kelurahan` — id, nama, kode, is_active. Direferensikan `pemohon` dan
  `jadwal_pelayanan` (menggantikan string bebas + array hardcode).
- `jenis_surat` — + `template_view` (nama blade template), `fields` JSON.
  Syarat lampiran (mis. pengantar RT/RW) **per-jenis**: dimodelkan sebagai
  field `{"name": "pengantar_rt_rw", "type": "file", "required": true}` di
  dalam `fields` — **bukan** kolom `wajib_pengantar_rt_rw` terpisah. File
  tersimpan di `media` morph dengan `collection` = nama field. Satu mekanisme
  untuk semua input (text/date/file), satu form renderer.
- `kategori_pengaduan` — tetap.
- `jadwal_pelayanan` — `kelurahan` string → `kelurahan_id` FK; kolom
  `kecamatan` dihapus.

### Core (backbone tiket)

- `pemohon` — nik unique(16), user_id nullable→users, kelurahan_id nullable,
  name, phone, email, alamat.
- `tiket` — nomor_tiket unique, pemohon_id, morphs `detail`
  (**alias morph map**: `pengajuan_surat` / `pengaduan` — bukan FQCN), status,
  channel, judul, keterangan, assigned_to, selesai_at.
  Index: `[status, created_at]`, `[pemohon_id, created_at]`.
- `status_log` — append-only, tiket_id, status_from/to, user_id, catatan.
- `pengajuan_surat` — jenis_surat_id (restrictOnDelete), keperluan, data JSON,
  **nomor_surat nullable unique**.
- `pengaduan` — kategori_pengaduan_id (restrictOnDelete), deskripsi, lokasi,
  lat/lng, **is_anonim**, **jenis_laporan**, **tanggal_kejadian**.
- `tiket_counters` — periode (YYMM) unique, last_seq.
- `surat_counters` — periode (YYYY) unique, last_seq.

### Pendukung

- `notifikasi_wa` — tiket_id nullable, phone, pesan, status
  (pending/terkirim/gagal), error, sent_at.
- `agenda` — judul, deskripsi, lokasi, mulai_at, selesai_at, is_published.
- `galeri` — judul, keterangan, is_published; gambar via `media` morph.
- `berita`, `settings` (+key profil website: logo, nama kecamatan, alamat,
  telepon, sosmed, embed map), `media` (morph `mediable`), `users` + RBAC.

### Role

`super-admin`, `admin`, `petugas` (scope Tiket read+update, Pemohon
read+create+update), `warga` (passwordless), `user`/`visitor` (bawaan
boilerplate).

## 7. Prinsip ACID (wajib dipertahankan di semua kode baru)

- **Atomicity** — setiap pembuatan tiket = satu `DB::transaction` utuh
  (pemohon + detail + counter + tiket + status_log). Gagal satu → batal semua.
- **Consistency** — FK `restrictOnDelete` untuk master data (bukan cascade —
  salah hapus master tidak boleh menghapus data warga); unique constraints;
  status hanya via enum + guard transisi `TiketStatus::transitions()`;
  morph map di-enforce (alias, bukan FQCN).
- **Isolation** — penomoran tiket/surat via **upsert atomik**
  (`INSERT ... ON DUPLICATE KEY UPDATE last_seq+1`) + `lockForUpdate` saat baca
  balik. Pola `first() ?: create()` untuk counter **dilarang** (race saat dua
  request pertama di periode baru).
- **Durability / side-effects** — efek eksternal (WA, tulis file PDF) hanya
  `afterCommit`, tidak pernah di dalam transaksi.

## 8. Urutan implementasi

1. **Bersih-bersih boilerplate** (modul demo Product, dsb.)
2. **Redesign DB** — migration + model + enum + seeder; hapus multi-tenancy;
   tabel baru; fix bug morph FQCN di `PengaduanPublicController`; fix race
   counter → `migrate:fresh --seed` + test suite hijau
3. **Smart Citizen** (cek status guest) — melengkapi loop pengaduan yang sudah
   jalan
4. **Auth warga** — OTP engine + login by NIK (tidak ada halaman register —
   registrasi implisit, §3; driver WA `log` dulu)
5. **Persuratan** — form dinamis (blok identitas + fields JSON termasuk
   lampiran per-jenis), OTP saat submit, antrian petugas, dompdf + template +
   nomor surat
6. **Notifikasi WA** — adapter + job + log; sambungkan ke semua trigger
7. **Konten landing** — agenda, galeri, halaman admin Profil Website

## 9. Bug yang diketahui & harus dibereskan di fase 2

- `PengaduanPublicController::store()` menyimpan `detail_type` sebagai FQCN
  (`App\Models\Pengaduan`) padahal morph map menetapkan alias `'pengaduan'` —
  data tidak konsisten, `whereHasMorph()` di statistik tidak menghitungnya.
- Race condition pembuatan `tiket_counters` pertama di periode baru (lihat §7
  Isolation).
- Daftar kelurahan hardcode di 2 tempat (`PengaduanPublicController::create()`
  dan kolom string `jadwal_pelayanan.kelurahan`) → tabel `kelurahan`.
- `jadwal_pelayanan.kecamatan` default typo `'Sorean'`.
