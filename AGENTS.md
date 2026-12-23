# AGENTS.md — n8n-custom

Instruksi utama untuk AI/coding agent di repo ini. Repo ini **publik**:
semua konten di sini boleh dibaca siapa pun — JANGAN pernah menuliskan
secret, nilai `.env` asli, domain internal, atau konteks bisnis/operasional
private ke repo ini.

## 1. Identitas & kontrak pembagian tugas

Repo ini adalah **pabrik image Docker** untuk deployment n8n self-host
(queue mode). Ia **tidak menjalankan apa pun** — tidak ada container
produksi yang hidup dari sini.

Pembagian tugas yang disepakati (2026-09-04):

| Urusan | Di mana |
|---|---|
| Build & publish image (`Dockerfile`, `Dockerfile.runner`, config runner, CI) | **repo ini** (publik, GitHub) |
| Compose produksi yang berjalan, `.env` asli, update service/port/container baru, semua docs operasional | **repo deployment private terpisah** (lokal di server, tidak pernah dipublikasikan) |

Alur rilis satu-satunya:

```
push ke main (repo ini) → CI: gitleaks → build 2 image (base :stable)
  → resolve versi n8n aktual → push tag immutabel ke Docker Hub
  → DI REPO DEPLOYMENT: ganti 2 baris `image:` → docker compose up -d
```

**Agent tidak pernah mengedit repo deployment dari konteks repo ini**
dan sebaliknya. Perubahan di sini sampai ke produksi HANYA lewat pergantian
tag image di repo deployment.

## 2. Keputusan desain (ADR ringkas) — beserta buktinya

| # | Keputusan | Alasan & bukti |
|---|---|---|
| D1 | Base image memakai tag **`stable`** (bukan `latest`, bukan pin versi) | n8n merilis `n8nio/n8n:stable` dan `n8nio/runners:stable` **lockstep dari commit yang sama** — terverifikasi 2026-09-04 via Docker Hub API: digest `stable` == digest `2.37.9` di KEDUA image. Konsekuensi (ditangani di CI): versi aktual WAJIB di-resolve setelah build dan dijadikan tag immutabel, karena `stable` adalah tag bergerak. |
| D2 | Tag output immutabel: `<versi>` + `<versi>-<sha7>` + `latest` (pointer) | Rollback produksi = kembali ke tag versi lama. `latest` hanya kenyamanan, tidak dipakai sebagai satu-satunya acuan. |
| D3 | Runner **Playwright-only** (puppeteer/puppeteer-extra/stealth dihapus) | Keputusan owner 2026-09-04. Efek samping positif: flag keamanan `N8N_RUNNERS_ALLOW_PROTOTYPE_MUTATION` (docs n8n menyebut puppeteer sebagai contoh pemicunya) tidak perlu dinyalakan di awal. |
| D4 | Config runner berbasis **stock config resmi** (flag `--disallow-code-generation-from-strings` + `--disable-proto=delete` DIPERTAHANKAN) | Image lama (pendahulu) membuang flag itu demi puppeteer. Sekarang kembali ke default paling ketat; eskalasi hanya bila terbukti perlu (lihat §5). Baseline: `docker/images/runners/n8n-task-runners.json` di repo n8n-io/n8n (master). |
| D5 | **Tanpa autoscaler** (worker fixed, scale manual via `--scale`) | Keputusan owner 2026-09-04. Karena itu service worker & runner di compose referensi TIDAK memakai `container_name` (container_name memblokir `--scale`). |
| D6 | Image dipublish sebagai **`peakwine/n8n`** + **`peakwine/n8n-runner`** (namespace Docker Hub `peakwine`), tidak menimpa image lama | Konsisten dengan namespace image lain yang sudah dipakai (`peakwine/chatwoot`). Image lama (`trigidigital/tridi-n8n`/`tridi-n8n-runner`) tetap utuh = rollback absolut (tinggal kembalikan baris `image:` di repo deployment). |
| D7 | Repo publik sejak commit pertama | Sejarah bersih terjamin struktural. Konsekuensi: disiplin secret ketat (§10) + gerbang gitleaks di CI. |
| D8 | S3/Azure external storage TIDAK dipakai | Docs n8n: fitur berlisensi Business/Enterprise — n8n bahkan menolak start di mode `s3` tanpa lisensi. Edisi komunitas cukup dengan mode `database` (default queue mode sejak 2.0). |
| D9 | Multi-arch belum diaktifkan (amd64 saja) | Deployment target amd64; build QEMU arm64 memperlambat pipeline. Bisa ditambahkan nanti via buildx `--platform` bila dibutuhkan. |

## 3. Layout repo

```
Dockerfile                  # image utama (main/webhook/worker)
Dockerfile.runner           # image task runner (Code node, external mode)
n8n-task-runners.json       # config launcher runner (allowlist paket + flag node)
init-postgres.sh            # inisialisasi DB: pisahkan admin user vs app user
.github/workflows/build.yml # CI: gitleaks → build → resolve versi → push
scripts/build-local.sh      # builder lokal (resep sama dgn CI)
examples/                   # compose referensi + .env.example (untuk fresh install;
                            #   TIDAK mirror dari deployment produksi)
AGENTS.md / CLAUDE.md       # dokumen ini (CLAUDE.md = symlink ke AGENTS.md)
```

## 4. Isi image & mengapa polanya begitu

**Kenapa multi-stage `COPY --from=builder`?** Image resmi n8n (`n8nio/n8n`)
dan runner (`n8nio/runners` ≥ v2.1.0) dikirim **tanpa `apk`**. Satu-satunya
cara menambahkan binary sistem (chromium, ffmpeg, imagemagick, dll.) adalah
menyalinnya dari stage Alpine biasa — termasuk library shared `.so` dan
font. Ini pola yang diakui docs n8n (lihat "Adding extra dependencies" di
halaman *Set up task runners*).

**Paket npm/Python di runner** di-install langsung ke direktori runtime
runner (`/opt/runners/task-runner-javascript` via `pnpm add`, venv Python via
`uv pip install`) — boleh dilakukan tanpa apk sejak runners ≥ 1.121.0. Setiap
paket yang ditambahkan **wajib** juga masuk allowlist `n8n-task-runners.json`
(`NODE_FUNCTION_ALLOW_EXTERNAL` / `N8N_RUNNERS_EXTERNAL_ALLOW`), kalau tidak
Code node tidak bisa meng-importnya. Allowlist ada di file config, BUKAN env
container — itu ketentuan docs untuk external mode.

**Versi Alpine builder (`ARG ALPINE_VERSION=3.23`) harus cocok dengan Alpine
base image resmi.** Saat upgrade, cek dulu:
`docker run --rm n8nio/n8n:stable cat /etc/os-release`.

## 5. Task runner: tangga hardening (baca sebelum melonggarkan apa pun)

Urutan eskalasi bila library/aksi Code node gagal jalan — jangan langsung
loncat ke langkah terakhir:

1. **Default (kondisi sekarang):** flag stock utuh + TANPA
   `N8N_RUNNERS_ALLOW_PROTOTYPE_MUTATION`. Uji dulu di sini.
2. **Env-only:** set `N8N_RUNNERS_ALLOW_PROTOTYPE_MUTATION=true` pada
   environment container runner (bukan edit file config). Dokumentasikan
   library pemicunya di §11 (log).
3. **Terakhir, argumen node:** baru pertimbangkan melepas
   `--disable-proto=delete` dari `n8n-task-runners.json`. Ini pelonggaran
   permanen — wajib ADR baru di §2.

Gejala yang biasanya memicu: `playwright-extra` (sistem plugin-nya menambal
objek browser) gagal register plugin, error mengandung kata
`proto`/`prototype`/`not a function` pada proses inisialisasi library.

## 6. CI — syarat, gerbang, dan secrets

Alur: `security-scan` (gitleaks, scan seluruh history) → `build`
(build `--pull` supaya tag `stable` di-resolve segar → jalankan
`n8n --version` di dalam image → tag `:<versi>`, `:<versi>-<sha7>`, `:latest`
→ push → ringkasan tertulis di job summary).

Secrets GitHub yang wajib diisi (nama saja, nilainya tidak pernah ada di repo):
`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` (akses key Docker Hub, bukan password
akun). Tanpa keduanya job build gagal — sengaja: jangan pernah menonaktifkan
gerbang gitleaks untuk "ngebut".

Trigger: push ke `main` yang menyentuh `Dockerfile`, `Dockerfile.runner`,
`n8n-task-runners.json`, atau workflow itu sendiri; plus `workflow_dispatch`
(manual dari tab Actions) dengan input opsional `n8n_base` — isi versi pin
(mis. `2.32.7`) untuk **build paritas**: image baru dengan versi n8n yang
sama persis dengan yang berjalan di produksi, supaya saat cutover Fase 1
satu-satunya variabel yang berubah adalah resep image, bukan versi n8n.

## 7. Runbook rilis image → deploy

1. Pastikan CI hijau; catat tag versi yang di-publish (lihat job summary).
2. Di **repo deployment** (bukan di sini): edit `image:` main/webhook/worker
   → `peakwine/n8n:<versi>` dan runner →
   `peakwine/n8n-runner:<versi>` (versi SAMA untuk keduanya).
3. `docker compose pull && docker compose up -d`.
4. Verifikasi: semua container healthy (`/healthz`), log runner menunjukkan
   koneksi ke broker `http://n8n-worker:5679`, lalu uji workflow staging.
5. Rollback: kembalikan baris `image:` ke tag lama → `up -d`. Tag versi tidak
   pernah ditimpa, jadi rollback selalu tersedia.

## 8. Runbook upgrade berkala (rutin, disarankan bulanan)

1. Baca [release notes 2.x] + [v2 breaking changes] docs n8n untuk rentang
   versi yang dilewati.
2. Cek baseline Alpine masih cocok:
   `docker run --rm n8nio/n8n:stable cat /etc/os-release` — bila naik,
   update `ARG ALPINE_VERSION` di kedua Dockerfile dalam commit yang sama.
3. Cek lockstep masih berlaku (opsional tapi murah): bandingkan
   `docker image inspect n8nio/n8n:stable` vs `n8nio/runners:stable` —
   `last-updated`-nya satu rilis bersama.
4. Trigger build (push kecil yang menyentuh path trigger, atau
   `workflow_dispatch`), lalu ikuti runbook rilis (§7).
5. Pantau 24 jam pertama; catat insiden di §11.

[release notes 2.x]: https://docs.n8n.io/changelog/release-notes-2.x
[v2 breaking changes]: https://docs.n8n.io/changelog/v20-breaking-changes

## 9. Troubleshooting log (berjejaring — tambahkan setiap insiden)

| Gejala | Penyebab | Solusi |
|---|---|---|
| Setelah pindah folder / compose dijalankan dari direktori lain, n8n "hilang semua datanya" (instance kosong) | Compose menamai volume `<project>_<volume>`; project name default = **nama folder**. Folder beda → volume baru kosong. | Selaraskan: jalankan dari folder yang sama, ATAU kunci dengan top-level `name:` di compose. Jangan pernah menghapus volume lama saat panik — datanya masih ada. |
| Runner tidak konek ke broker ("connection refused" ke :5679) | `N8N_RUNNERS_TASK_BROKER_URI` salah alamat, atau instance n8n belum set `N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0` (default hanya localhost). | Cek env kedua sisi; URI menunjuk ke container worker/instance yang benar. |
| `apk: not found` saat coba modif Dockerfile | Memang begitu di image resmi (apk dibuang). | Multi-stage `COPY --from` dari stage Alpine — jangan `RUN apk add` di final stage. |
| Build runner gagal `MODULE_NOT_FOUND ... corepack/dist/corepack.js` (insiden CI run pertama, 2026-09-04) | Base runner baru pakai Node ≥25 yang **tidak lagi membundel corepack**, dan runtime-nya juga tanpa npm. Resep corepack adalah warisan image lama (Node 24). | Pakai binary `pnpm` langsung (`pnpm add ...`) — memang disertakan n8nio/runners supaya image bisa di-extend. Tambahkan `--config.minimum-release-age=0` (pnpm 11 default menolak dep yang dipublish <24 jam; sama seperti flag build upstream). |
| `pnpm: Permission denied` (exit 126) saat build runner (insiden CI run kedua, 2026-09-04) | **Bug image resmi n8nio/runners** (terverifikasi pada 2.37.9): symlink `/usr/local/bin/pnpm` menunjuk `bin/pnpm.cjs` yang terbit **tanpa bit eksekusi (mode 644)** — jalankan `pnpm` di image apa adanya pun gagal, bahkan sebagai root. | `RUN chmod +x /usr/local/lib/node_modules/pnpm/bin/pnpm.cjs pnpx.cjs` sebelum dipakai (sudah permanen di Dockerfile.runner). |
| Code node Python error `"Import of external package 'X' is disallowed"` padahal X bukan kode user (insiden produksi 2026-09-04: `pytz` lalu `numexpr` dari dalam pandas) | Sandbox runner mengubah **setiap** import yang diblok allowlist jadi *Security violation* — termasuk probe opsional `try: import X except ImportError` di dalam pandas (pytz, numexpr, bottleneck, pyarrow…). Menaikkan allowlist satu-satu = whack-a-mole. | `N8N_RUNNERS_ALLOW_TRANSITIVE_IMPORTS=true` (env-override python di `n8n-task-runners.json`) — import oleh paket ter-allowlist tak dicek; import user masih dijaga. Dipilih karena semua paket di venv dikurasi Dockerfile sendiri (syarat kepercayaan versi docs). Paket yang tidak ter-install kembali gagal senyap → pandas fallback normal. |
| Paket npm di runner "module not found" padahal sudah di-install | Belum masuk allowlist `NODE_FUNCTION_ALLOW_EXTERNAL`, atau library butuh `N8N_RUNNERS_ALLOW_PROTOTYPE_MUTATION` (lihat tangga §5). | Allowlist dulu; eskalasi tangga bila perlu. |
| `docker compose up -d --scale n8n-worker=2` error konflik nama | Service memakai `container_name` fixed. | Hapus `container_name` dari service yang ingin di-scale. |
| Docker Hub menampilkan arsitektur `unknown/unknown` pada tag | Attestasi/provenance buildx. | Nonaktifkan dengan `--provenance=false` (tidak dipakai di pipeline ini). |
| Error `database files are incompatible with server` setelah bump image postgres | Lompat major version PostgreSQL; data dir tak bisa dibuka versi baru. | Ikuti prosedur upgrade resmi PG (`pg_dumpall` / pg_upgrade). postgres:18+ wajib eksplisit `PGDATA` (default pindah lokasi). |
| Setelah upgrade base, `chmod`/path pnpm lama mem-fail-kan build runner (`No such file or directory`) | Layout `pnpm` di n8nio/runners berubah antar versi (≤2.37: symlink ke `pnpm.cjs`; 2.41+: binary statis `/usr/local/bin/pnpm`, tanpa `pnpx`). | Jangan salin resep buta — inspeksi base baru (`which pnpm` + `ls -la /usr/local/bin/pnpm`) dan sesuaikan Dockerfile.runner; catat di §11. |
| Image build sukses tapi versi n8n "diam-diam" beda dari harapan | `stable` adalah tag bergerak — itu sifatnya (D1). | Selalu deploy pakai tag versi (bukan `latest`) yang tercatat di job summary CI. |

## 10. Aturan keamanan repo publik (WAJIB untuk agent & kontributor)

1. **Tidak ada secret di repo maupun history** — nilai nyata hanya di GitHub
   secrets (CI) dan `.env` di repo deployment. `.env` apa pun selain
   `.example` sudah diblokir `.gitignore`; gerbang gitleaks memverifikasi.
2. Jangan commit hasil `docker inspect`, `docker compose config` (hasil
   interpolasi!), `pg_dump`, export credentials n8n, atau screenshot yang
   menampakkan nilai.
3. Konteks bisnis/operasional (domain, nama proyek, ID workflow, riwayat
   insiden produksi) TIDAK boleh ditulis di repo ini — itu hidup di repo
   deployment private.
4. Saat menambah dependensi baru: cek lisensinya kompatibel; cantumkan di
   README tabel isi image; allowlist di config runner.
5. Sebelum push ke publik pertama kali / setelah menulis file baru yang
   menyentuh config: jalankan gitleaks lokal
   (`scripts/` tidak menyediakan — jalankan binary gitleaks langsung) atau
   andalkan gerbang CI — tapi jangan pernah menonaktifkan gerbang itu.

## 11. Log progres

### 2026-09-04 — Fase 0: repo dibentuk (commit pertama)

- Analisis awal: scrape docs n8n terbaru (docs baru-baru ini direstrukturisasi;
  halaman lama "build custom image" dihapus — guidance kini di *Set up task
  runners*), verifikasi Docker Hub API (lockstep `stable` n8n↔runners pada
  2.37.9), audit image produksi sebelumnya (base unpinned `:latest`, runner
  tertinggal sebulan → pelanggaran aturan versi-match).
- Keputusan D1–D9 (§2) diambil; config runner ditulis ulang dari stock config
  resmi (flag hardening dipertahankan, allowlist dibersihkan dari puppeteer).
- CI: gitleaks v8.24.3 + build dua image + resolve versi + tag immutabel.
- Yang belum (menunggu perintah owner): set 2 GitHub secrets Docker Hub,
  build pertama via CI, lalu Fase 1 (deploy awal ke produksi, ganti baris
  `image:` di repo deployment) dan Fase 2 (upgrade ke stable terbaru).
- Rencana fase: 0 = repo+CI (risiko nol, produksi tak tersentuh) → 1 =
  deploy image baru versi-match sebagai baseline → 2 = upgrade base ke
  stable terbaru (hari terpisah) → 3 = opsional fitur env baru (mis.
  durable scheduler, `N8N_SCHEDULER_ENABLED` +
  `N8N_USE_WORKFLOW_PUBLICATION_SERVICE`, GA sejak n8n 2.36).

### 2026-09-04 — Insiden CI #1 & perbaikan (run 33832994120)

- Gagal di `pnpm add`: resep warisan memanggil corepack via path
  `/usr/local/lib/node_modules/corepack/...` — Node 26 di base baru tidak
  lagi membundel corepack, dan runtime tidak punya npm (dikonfirmasi dari
  Dockerfile resmi `docker/images/runners/Dockerfile` master: pnpm
  disalinkan sebagai binary mandiri *untuk memudahkan extend*).
- Fix: `pnpm add --prod --no-lockfile --config.minimum-release-age=0 ...`
  (flag release-age meniru build upstream; pnpm 11 default menolak
  dependensi umur <24 jam).
- Pelajaran: **resep lama jangan disalin buta** — selalu cek Dockerfile
  base di master n8n saat base `stable` bergeser (kebiasaan ini masuk
  runbook upgrade §8). Gitleaks gate lolos; job build jalan setelah fix.

### 2026-09-04 — Optimasi queue mode + insiden pandas transitive imports

- Optimasi produksi diterapkan: `EXECUTIONS_DATA_SAVE_ON_PROGRESS=false`
  (data eksekusi akhir tetap tersimpan — verifikasi UI/log utuh; steady-state
  DB turun dr 2,1 GB execution_data) dan `LANGCHAIN_TRACING_V2=false`
  (tracing LangSmith dimatikan, tak dipakai lagi).
- Insiden "Import of external package 'pytz' is disallowed" di Code node
  Python produksi → 3 iterasi fix terdokumentasi (allowlist → install deps →
  `N8N_RUNNERS_ALLOW_TRANSITIVE_IMPORTS=true`), uji end-to-end via workflow
  canary (2 eksekusi gagal → 1 sukses penuh, tz_localize Asia/Jakarta OK).
  Lihat baris troubleshooting terbaru di §9.
- Temuan yang DITUNDA (belum dieksekusi, keputusan owner): blokir
  `/metrics` dari internet (kini HTTP 200 publik!) dan aktifkan
  `N8N_METRICS_INCLUDE_SCHEDULER_METRICS`.

### 2026-09-04 — /metrics diblok dari publik + metrik scheduler aktif

- Arsitektur edge terverifikasi: **Cloudflare → nginx aaPanel (pemegang eksklusif
  :80/:443)**; OpenLiteSpeed di server yang sama hanya di :7080 tanpa satu pun
  vhost peakwine (dual webserver terbukti tidak saling menyentuh).
- Blok `/metrics` + `/metrics/` (`return 404`) disisipkan di seksi
  `#SERVER-BLOCK` pada `auto.peakwine.id.conf` & `api.peakwine.id.conf`
  (aaPanel: /www/server/panel/vhost/nginx/). Verifikasi: publik 404 di kedua
  domain, `127.0.0.1:5678/metrics` tetap 200 (scrape internal), editor +
  webhook + domain utama + subdomain lain 200 semua. Backup file:
  `~/backups/nginx/*pre-metrics-block-20260904-1344`.
- `N8N_METRICS_INCLUDE_SCHEDULER_METRICS=true` aktif; metrik terverifikasi
  (`n8n_scheduler_tasks_pending 3`, `tasks_due 0`, `oldest_pending_age 0`).
- ⚠️ Catatan jangka panjang: kalau situs ini di-**hapus lalu dibuat ulang** di
  aaPanel, vhost di-generate ulang dari template dan blok ini hilang — cek
  ulang setelah operasi panel semacam itu.

### 2026-09-04 — Fase 1+2+3 dieksekusi di produksi (image swap → 2.37.9 → scheduler ON)

- Prasyarat: owner konfirmasi tidak ada workflow puppeteer & belum ada
  playwright-extra → baris `N8N_RUNNERS_ALLOW_PROTOTYPE_MUTATION` (×3) dan
  `PUPPETEER_EXECUTABLE_PATH` (×1) dihapus dari compose produksi =
  pengaman runner kembali standar pabrik.
- Pra-deploy: `pg_dump` 1,2 GB (format custom, 916 entri TOC, diverifikasi
  `pg_restore -l`), backup compose, catat image-ID lama (rollback presisi).
- Compose produksi berubah: 2 baris `image:` → `peakwine/n8n:2.37.9` +
  `peakwine/n8n-runner:2.37.9`; tambah `name: n8n` (kunci nama project/
  volume, perilaku identik); 2 env durable scheduler. `.env` tidak disentuh.
- Hasil: migrasi DB 2.32.7→2.37.9 otomatis mulus; semua workflow
  ter-aktivasi ulang; runner terdaftar ke broker; eksekusi mengalir
  (11 selesai/90 dtk); healthz main+webhook HTTP 200; worker healthy ~45 dtk
  (awal "unhealthy" transisi = loading 30+ workflow, normal).
- Durable scheduler ON: log `Scheduler started`; tabel baru `scheduled_job`
  (3 jadwal), `scheduled_task` (10 run termaterialisasi),
  `workflow_publication_trigger_status` (38 trigger). **Poll triggers
  sengaja OFF** (docs: belum 100% stabil utk produksi).
- Rollback: (a) image/env saja = edit compose balik + `up -d`; (b) PENUH =
  (a) + restore dump `n8n-pre-2.37.9-20260904-1055.dump` — **skema DB sudah
  termigrasi 2.37.9**, image 2.32.7 lama tidak dijamin kompatibel.

### 2026-09-04 — Insiden CI #2 & perbaikan (run 33833257597)

- `pnpm: Permission denied` (126). Terverifikasi langsung di dalam image
  resmi `n8nio/runners:stable` (2.37.9): symlink `/usr/local/bin/pnpm`
  menunjuk `pnpm.cjs` yang ber-mode 644 (tanpa exec bit) — bug upstream.
- Fix permanen di Dockerfile.runner: `chmod +x pnpm.cjs pnpx.cjs`.
- **Prosedur baru**: sebelum push, build & smoke test LOKAL dulu
  (`docker build -f Dockerfile.runner -t peakwine/n8n-runner:localtest .`
  + smoke: import playwright-core/libraries JS, `chromium-browser --version`,
  import paket Python, cek launcher). Build lokal sukses; smoke lulus semua
  (playwright-core OK, Chromium 149 Alpine, pandas 3.0.5/numpy 2.5.2,
  launcher + config di tempatnya).

### 2026-09-30 — Upgrade base ke n8n 2.41.3 (alpine 3.24, resep disesuaikan)

- Riset: stable resmi = 2.41.3 (rentang 2.38–2.41 tanpa breaking change yang
  menyentuh task runners/queue mode/scheduler/postgres).
- Resep berubah (commit `ca676e2`): `ALPINE_VERSION` 3.23→3.24 (base 2.41.3
  = alpine 3.24), dan **workaround `chmod pnpm.cjs` dihapus** — sejak base
  2.41.x, `/usr/local/bin/pnpm` = binary statis mandiri (0755) dan `pnpx`
  sudah tidak ada; path lama `node_modules/pnpm/bin/pnpm.cjs` hilang sehingga
  chmod lama justru mem-fail-kan build (ketemu di build lokal, sebelum push).
- Prosedur jalan sesuai runbook: build+smoke lokal dengan pin
  `N8N_BASE=2.41.3` (JS: playwright-core 1.63/playwright-extra/mailparser OK;
  Python: pandas 3.0.6/numpy/pytz OK; Chromium 152; main resolve 2.41.3),
  lalu push + `workflow_dispatch` ter-pin (run 36662018719) → publish
  `2.41.3` untuk kedua image.
- Deploy produksi oleh repo deployment: dump DB pra-upgrade (2,1 GB, TOC
  1.089 entri terverifikasi), 4 container di-recreate, migrasi DB bersih,
  worker healthy ~20 dtk, launcher js+py registered, eksekusi mengalir.
- **Temuan (belum ditindak, keputusan terpisah):**
  (a) `ffmpeg` di image MAIN terindikasi rusak SEJAK build 2.37.9 —
  libavdevice alpine butuh ~120 lib (libdrm/libxcb/X11/…) yang tidak
  disalin resep selective-COPY; tidak ada workload yang memakainya di
  main (semua Code node eksekusi di runner, yang menyalin /usr/lib penuh
  dan ffmpeg-nya sehat). Fix opsi: COPY /usr/lib penuh (berat, risiko
  menimpa lib base hardened) vs hapus ffmpeg dari main vs biarkan.
  (b) Advisory 2.41.x di log worker: default `N8N_RUNNERS_TASK_TIMEOUT`
  akan diturunkan 300→60 dtk di versi mendatang — deployment disarankan
  set eksplisit.
- Canary python (workflow arsip di instance) belum bisa dijalankan saat
  upgrade ini (MCP instance terputus pasca-restart + workflow terarsip);
  bukti pengganti: smoke venv lokal + launcher-python registered + tidak
  ada workflow python aktif di produksi.

### 2026-09-30 — ffmpeg/ffprobe DIHAPUS dari image main (commit `f2e4f22`)

- Keputusan owner (menindak temuan latent-broken di atas): image main tidak
  perlu ffmpeg — semua pemrosesan media Code node hidup di image runner
  (yang menyalin `/usr/lib` penuh dan ffmpeg-nya sehat).
- Local smoke pin `N8N_BASE=2.41.3`: n8n 2.41.3, jq/git/gm/curl OK,
  ffmpeg+ffprobe hilang. CI re-publish (run 36665183395) menimpa tag
  `2.41.3` dengan digest baru — **catatan nuansa**: tag `<versi>` BISA
  tertimpa oleh rebuild versi sama; rollback presisi tetap tersedia via
  tag `<versi>-<sha7>` lama atau image-ID lokal (mis. main
  `37e624a8e673` pra-penghapusan ffmpeg).
- Deployment terapkan bersama pin env `N8N_RUNNERS_TASK_TIMEOUT=300`
  (advisory 2.41.x) dalam satu `up -d`; semua container healthy, runner
  js+py registered, ffmpeg terkonfirmasi hilang dari container main.




### 2026-11-08 — Upgrade base ke n8n 2.46.6 (runner config disinkronkan dgn stock)

- Riset rentang 2.42–2.47: tanpa breaking change yang menyentuh task
  runners/queue mode/scheduler/postgres. Durable scheduler menjadi default
  ON di 2.45 (deployment sudah eksplisit ON — netral). Banyak perbaikan
  queue-mode (claim idle worker, waiting executions, stop job lintas proses).
- Catatan kanal rilis: `n8nio/n8n:stable` saat riset = **2.46.6**, bukan
  2.47.x (rilis 2.47.x terbit 40 menit kemudian sebagai kanal beta/latest —
  pola lama: stable tertinggal satu minor dari newest). Target deploy tetap
  hasil resolve CI dari tag `stable` (D1).
- Base 2.46.6: alpine 3.24 (TIDAK berubah dari 2.41.3), Node v26.12.1 di
  kedua image, `pnpm` tetap binary statis 0755 + `uv` ada → Dockerfile
  kedua image TIDAK diubah.
- Perubahan resep SATU-SATUNYA (commit `b057387`): `n8n-task-runners.json`
  disinkronkan dengan stock config launcher base baru —
  (a) flag node `--no-experimental-webstorage` di args runner JS
  (implementasi upstream "Disable Node Web Storage in JS task runners"
  2.46.0; sekalian menghilangkan warning benign localStorage), dan
  (b) allowed-env baru `N8N_RUNNERS_GRACEFUL_SHUTDOWN_TIMEOUT` (js+py)
  serta `N8N_RUNNERS_SHUTDOWN_FORCE_KILL_MARGIN` (js). Allowlist kustom
  tetap utuh.
- Gotcha runbook lama: `docker run --rm n8nio/n8n:stable cat /etc/os-release`
  GAGAL ("Command cat not found") — entrypoint `n8n` mencegat argumen;
  pakai `--entrypoint /bin/sh ... -c 'cat /etc/os-release'`.
- Build + smoke lokal PASS semua (n8n 2.46.6; jq/git/gm/curl, ffmpeg absen
  by design; 3 flag node diterima + import playwright-core/extra/mailparser;
  pandas/numpy/pytz + tz_localize; Chromium 156; ffmpeg 8.1.3 di runner;
  launcher config ter-bake benar). CI run 42514169447 hijau → publish
  `2.46.6` + `2.46.6-b057387` + `b057387` + `latest` kedua image.
- Deploy produksi oleh repo deployment: dump pra-upgrade 3,7 GB (TOC 1.222),
  4 container recreate, migrasi DB bersih, semua healthy ±3 mnt, launcher
  js+py registered, eksekusi mengalir (17 sukses / 0 gagal di 8 mnt pertama).
- Observasi pasca-deploy (bukan error): WARN `[launcher:js] Found runner
  unresponsive (1/6)` ×2 beririsan `Runner process exited on idle timeout`
  — siklus hidup idle-shutdown + respawn runner, tidak berdampak (eksekusi
  Code node sukses persis di jendela warning tersebut).
- Canary python workflow (terarsip di instance) kembali TIDAK bisa
  dijalankan otomatis pasca-restart (pola sama dgn 30 Sep); bukti pengganti:
  smoke venv lokal PASS + launcher-python registered + eksekusi berjalan
  normal. **Follow-up sesi lanjutan (MCP hidup kembali): canary TUNTAS** —
  unarchive (kolom DB kini `isArchived` boolean, bukan `archived_at`),
  eksekusi manual success dgn output `ok:true` + sample tz `+07:00`
  (pandas/tz_localize utuh — allowlist & transitive imports tak beregresi),
  lalu diarsipkan kembali.

### 2026-12-09 — Upgrade base ke n8n 2.50.8 (tahap 1 v2 pra-major 3.x)

- Konteks kanal rilis: tag `stable` upstream sudah berpindah ke major
  `3.5.5`, sementara garis `v2` terbaru adalah `2.50.8`. Dipilih upgrade
  bertahap dengan pin `N8N_BASE=2.50.8` lebih dulu agar Migration Report v3
  dapat dijalankan tuntas di `2.x` sebelum cutover `3.x` (mengingat UI
  Migration Report dihapus sejak `3.5.0`).
- Base `2.50.8`: Alpine `3.24` (`3.24.4` di runner), Node `v26.13.0`,
  Python `3.13.18`, `pnpm 12.4.2` (binary statis 0755), `uv 0.8.14`, dan
  stock `n8n-task-runners.json` identik dgn baseline 2.46.x → tidak ada
  perubahan resep Dockerfile maupun config launcher.
- Smoke lokal PASS semua (`n8n` 2.50.8; `git 2.54.1`/`gm 1.3.47`/
  `jq-1.8.2`/`curl 8.23.0`, ffmpeg absen by design di main; 3 flag hardening
  JS + 9 paket allowlist `playwright-core 1.65.2`; Chromium `158.0.8127.107`;
  `ffmpeg 8.1.4`, GraphicsMagick `1.3.47`, ImageMagick `7.1.2-36` di runner;
  `pandas 3.1.2`/`numpy 2.5.5`/tz_localize `+07:00` & `import src.main`
  dengan flag sandbox `-I -B -X disable_remote_debug`; `/etc/n8n-task-runners.json`
  mode `644`).
- CI `workflow_dispatch` (`n8n_base=2.50.8`, run `48353438801`, gitleaks +
  build) hijau → publish `2.50.8`, `2.50.8-b2836f0`, `b2836f0`, dan `latest`
  untuk kedua image.
- Deploy produksi oleh repo deployment: dump pra-upgrade 1,1 GB (TOC 1.613
  entri terverifikasi), 4 container aplikasi recreate, 28 migrasi DB bersih,
  seluruh container healthy dalam 1m 37s, launcher JS+Python registered,
  eksekusi awal berjalan normal (10/10 sukses), dan canary Python
  dieksekusi tuntas (`ok:true` + `+07:00`) lalu diarsipkan kembali.

### 2026-12-10 — Upgrade major base ke n8n 3.5.5 (tahap 2, hapus gm dari main image)

- Konteks: upgrade major dari `2.50.8` ke `stable` resmi `3.5.5` setelah
  Migration Report v3 di `2.50.8` selesai diverifikasi bersih.
- Base `3.5.5`: main image berpindah ke DHI Alpine `3.24` (`ID="dhi"`),
  runner tetap Alpine `3.24.4`; Node `v26.13.1`, Python `3.13.18`, `pnpm
  12.4.2` (binary statis 0755), `uv 0.8.14`; stock `n8n-task-runners.json`
  tetap sama → `Dockerfile.runner` dan `n8n-task-runners.json` tidak diubah.
- **Temuan smoke lokal & perbaikan resep (commit `60a265d`)**: `gm version`
  di main image gagal (`Error loading shared library libGraphicsMagick.so.3`)
  karena base `n8nio/n8n` 3.x menghapus `graphicsmagick` pasca Edit Image v2
  beralih ke `napi-rs/canvas`, sehingga `/usr/bin/gm` hasil selective-COPY
  kehilangan library bersama-nya (dan sempat tersamar oleh `| head -n 1`
  tanpa `pipefail`). Solusi (selaras penghapusan `ffmpeg` 2026-09-30):
  hapus `graphicsmagick` dan `/usr/bin/gm` dari `Dockerfile` main image
  — `gm`, ImageMagick, dan `ffmpeg` tetap berfungsi penuh di image runner.
- Smoke lokal ulang PASS (`n8n` 3.5.5; `git 2.54.1`/`jq-1.8.2`/`curl
  8.23.0`; `ffmpeg`/`ffprobe`/`gm` absen by design di main; runner JS 9
  paket `playwright-core 1.65.2` + 3 flag hardening; Chromium
  `158.0.8127.107`; `ffmpeg 8.1.4`, GraphicsMagick `1.3.47`, ImageMagick
  `7.1.2-36`; Python `pandas 3.1.2`/`numpy 2.5.5`/tz_localize `+07:00` +
  `import src.main`; `/etc/n8n-task-runners.json` mode `644`).
- CI `workflow_dispatch` (`n8n_base=3.5.5`, run `48363986630`, gitleaks +
  build) hijau → publish `3.5.5`, `3.5.5-60a265d`, `60a265d`, dan `latest`
  untuk kedua image.
- Deploy produksi oleh repo deployment: dump pra-upgrade 1,1 GB (TOC 1.905
  entri terverifikasi), `N8N_DEFAULT_BINARY_DATA_MODE=database` dipin
  eksplisit dan 2 env usang era 2.x dibersihkan, 10 migrasi DB bersih,
  cutover selesai 58 dtk, seluruh container healthy, launcher JS+Python
  registered, eksekusi berjalan normal, dan canary Python dieksekusi tuntas
  (`ok:true` + `+07:00`) lalu diarsipkan kembali.

### 2026-12-23 — Upgrade base ke n8n 3.7.4 (Alpine 3.25 di main + runner, Node 26.15.1)

- Konteks: upgrade minor dalam garis `3.x` dari `3.5.5` ke `stable` resmi
  `3.7.4` (mencakup patch 4 advisory keamanan sejak `3.5.6`/`3.6.1`,
  perbaikan self-healing pool Postgres, durable scheduler lease, queue
  recovery sub-execution, serta Node.js `26.15.1`; tanpa breaking change).
- Base `3.7.4`: kedua image naik ke Alpine `3.25` (`n8nio/n8n:3.7.4` =
  Alpine `3.25.0`, `n8nio/runners:3.7.4` = Alpine `3.25.1`); Node
  `v26.15.1`, Python `3.13.18`, `pnpm` tetap binary statis `0755`,
  `uv 0.8.14`, dan stock `n8n-task-runners.json` identik (0 diff) dengan
  baseline `3.5.5`. Upstream menghapus `pip` dari runner, tidak berdampak
  karena resep memakai `uv pip install`.
- Perubahan resep (commit `9de7a2a`): `ARG ALPINE_VERSION` dinaikkan
  `3.24` → `3.25` di `Dockerfile` dan `Dockerfile.runner` (push `[skip ci]`
  lalu dispatch ter-pin `n8n_base=3.7.4`).
- Smoke lokal PASS semua (`n8n` `3.7.4`; `git 2.56.1`/`jq-1.8.2`/
  `curl 8.24.0`, `ffmpeg`/`ffprobe`/`gm` absen by design di main; runner
  JS 9 paket `playwright-core 1.66.1` + 3 flag hardening; Chromium
  `159.0.8154.58`; `ffmpeg 9.1`, GraphicsMagick `1.3.49`, ImageMagick
  `7.1.2-38`; Python `pandas 3.1.2`/`numpy 2.5.5`/tz_localize `+07:00` +
  `import src.main`; `/etc/n8n-task-runners.json` mode `644`).
- CI `workflow_dispatch` (`n8n_base=3.7.4`, run `51205936497`, gitleaks
  + build) hijau → publish `3.7.4`, `3.7.4-9de7a2a`, `9de7a2a`, dan
  `latest` untuk kedua image.
- Deploy produksi oleh repo deployment: dump pra-upgrade 1,0 GB (TOC 1.970
  entri terverifikasi), 26 migrasi DB bersih, 6/6 container healthy dalam
  97 dtk, launcher JS+Python registered, header CSP aktif normal, eksekusi
  berjalan normal tanpa error, dan canary Python dieksekusi tuntas
  (`ok:true` + `+07:00`) lalu diarsipkan kembali.
