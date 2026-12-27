# TODO List — SEKIRA Development (v1.0.0)

**Dokumen acuan:** SEKIRA Development Guidelines v1.0.0 — `docs/README.md`
**Prinsip eksekusi:** setiap build **WAJIB** menjalani siklus berurutan **BUILD → AUDIT → TEST → FIX** sebelum build berikutnya dimulai. Tidak ada build yang boleh ditandai selesai jika salah satu fase belum hijau.

---

## 0. Aturan Main Siklus per Build

### 0.1 Definisi Fase

| Fase | Isi | Gate Keluar |
|---|---|---|
| **BUILD** | Implementasi kode, migrasi, event, metrik, dokumentasi, prompt/playbook bila relevan | Kode ada, event terdaftar di katalog, docs diperbarui |
| **AUDIT** | Review arsitektur + `import-linter` + checklist keamanan + threat model + ADR + anti-overclaim | 0 temuan blocker/major |
| **TEST** | Unit, contract, integration, e2e, security, eval smoke, benchmark (bila relevan) + seluruh CI gates | Semua test & CI hijau |
| **FIX** | Perbaiki semua temuan, tambah regression test per temuan, catat debt/ADR/insiden, ulangi AUDIT + TEST | 0 temuan terbuka, siklus ditutup |

### 0.2 Checklist AUDIT Global (berlaku untuk semua build)

- [ ] **A1 — Separation of concerns:** Planner, Verifier, Executor, Graph modul terpisah; tidak ada modul yang mengusulkan sekaligus menyetujui aksi (§2.1)
- [ ] **A2 — Import rules §4.2:** semua slice hanya impor `core`; dilarang impor `domain.py`/`repo.py` slice lain; `core` tidak impor slice; `graph`/`scope`/`approval` tidak impor `planner`/`executor`; tanpa siklus
- [ ] **A3 — Anti-pattern check §2.3:** tidak ada god orchestrator, prompt-as-policy, trusted observation, silent fallback, self-reported success, unbounded memory
- [ ] **A4 — Complexity budget §4.7:** slice ≤ 12; simbol publik per `api.py` ≤ 25; node graph ≤ 5.000/run; search node ≤ 200/keputusan; langkah ≤ 200/run; refleksi ≤ 50/run
- [ ] **A5 — Fail-closed & error:** default deny, timeout = deny, error domain eksplisit, validasi di boundary
- [ ] **A6 — Secrets & PII:** tidak ada secret di log/env sandbox; PII diredaksi default; token short-lived
- [ ] **A7 — Event & audit:** event punya `schema_version`, `seq` monoton per run; audit log append-only + hash chain; field minimum §9.8
- [ ] **A8 — Threat model:** update tabel T1–T10 bila build menyentuh permukaan serangan
- [ ] **A9 — ADR:** setiap penyimpangan dari dokumen dicatat sebagai ADR di `docs/adr/`
- [ ] **A10 — Anti-overclaim §15:** tidak ada frasa terlarang; klaim kapabilitas menautkan artifact eval

### 0.3 Checklist TEST Global

- [ ] Unit test domain/policy/parser (pytest + hypothesis untuk properti)
- [ ] Contract test: JSON Schema event, output prompt, tool adapter
- [ ] Integration test: slice + Postgres 17 + Redis 7.4 (testcontainers)
- [ ] Negative test: deny-by-default, timeout, input tidak valid, replay
- [ ] Regression test untuk setiap bug yang pernah ditemukan
- [ ] CI gates §13.4: (1) lint+format, (2) type check, (3) unit+contract, (4) integration, (5) import-linter, (6) security scan, (7) eval smoke, (8) license check
- [ ] Performance budget §13.5 bila build menyentuh jalur kritis

### 0.4 Checklist FIX Global

- [ ] Perbaiki semua temuan blocker/major
- [ ] Tambah minimal 1 regression test per temuan
- [ ] Re-run AUDIT + TEST sampai 0 temuan
- [ ] Catat debt di register / ADR / insiden bila perlu
- [ ] Update changelog §18.2

### 0.5 Definition of Done per Fitur (§14)

- [ ] Kode + test + tipe + dokumentasi + event + metrik + audit + penanganan failure + update threat model + eval (jika kapabilitas) + ADR (jika menyimpang)

---

## 1. Ringkasan Milestone

| Milestone | Fokus | Jumlah Build | Exit Criteria |
|---|---|---:|---|
| **M0** | Foundation | 13 | Engagement → scope signed → no-op action di sandbox → SSE stream → kill switch < 2 s; CI hijau |
| **M1** | Execution | 11 | Recon playbook di lab berjalan; semua aksi diaudit; upaya scope violation diblokir; evidence ter-hash |
| **M2** | Intelligence | 12 | Planner memilih aksi valid pada 20 skenario lab; trace pencarian dapat direplay; reward vector tercatat; tidak ada klaim tanpa evidence yang di-commit |
| **M3** | Control | 7 | Aksi A3 terblokir sampai approval; sesi terminal terekam; laporan dengan tautan evidence |
| **M4** | Validation | 7 | Eval baseline n ≥ 10; clean solve rate terukur; scope violations = 0; injection suite lulus target; p95 budget terpenuhi |
| **M5** | Extension | 6 | Manifest plugin tervalidasi; MCP server ter-pin; playbook versioned; fallback model teruji |
| **X** | Cross-cutting | 4 | ADR lengkap, docs & rilis, anti-overclaim gate, backup/restore & retensi |

---

# M0 — Foundation

> **Exit criteria M0:** Engagement → scope signed → no-op action di sandbox → SSE stream → kill switch < 2 s; CI hijau.

## B0.1 — Repo Scaffold & Tooling
`Ref: §12.1, §12.2, §12.3, §4.1, §4.2`

**BUILD**
- [ ] Buat struktur repo sesuai §12.2: `apps/api/src/sekira/{core,engagements,scope,planner,search,verifier,executor,graph,approval,reporting,observability,registry,models}`, `apps/web`, `prompts/`, `playbooks/`, `migrations/`, `tests/{unit,integration,contract,e2e,evals}`, `deploy/`, `docs/adr/`
- [ ] `pyproject.toml` + `uv` lockfile; `.python-version` = 3.13; `VERSIONS.lock`
- [ ] Konfigurasi Ruff (ketat), mypy strict (atau pyright), pytest + pytest-asyncio + hypothesis
- [ ] Konfigurasi `import-linter` untuk 5 aturan §4.2
- [ ] Scaffold `apps/web`: TypeScript 5.x + React + Vite + Vitest + Playwright
- [ ] Pre-commit hooks + perintah standar §12.3 (`uv sync`, `ruff`, `mypy`, `pytest`, `pnpm test/build`)

**AUDIT**
- [ ] Versi memenuhi floor §12.1 (Python 3.13, Postgres 17, Redis 7.4, FastAPI, SQLAlchemy 2.x + Alembic, psycopg 3, LiteLLM)
- [ ] Tidak ada komponen EOL; lockfile ada dan di-pin
- [ ] Aturan import-linter benar-benar menegakkan §4.2
- [ ] Jumlah slice ≤ 12; tidak ada slice di luar daftar §4.1

**TEST**
- [ ] `uv sync` bersih di environment baru
- [ ] `uv run ruff check .` dan `ruff format --check .` hijau
- [ ] `uv run mypy apps/api/src` hijau
- [ ] `uv run pytest` (collect) berjalan
- [ ] `pnpm --dir apps/web test` dan `pnpm --dir apps/web build` hijau
- [ ] `lint-imports` hijau

**FIX**
- [ ] Pin versi yang gagal resolve; perbaiki lint/type error; pastikan CI lokal hijau
- [ ] Tambah regression test bila ada perbaikan konfigurasi

**Exit:** repo dapat di-clone dan seluruh perintah standar hijau.

---

## B0.2 — Core Kernel
`Ref: §4.3, §4.4, §5.2, §7.4`

**BUILD**
- [ ] Tipe inti: `RunState`, `ActionClass` (A0–A5), `VerdictDecision`, `Tier` (V0–V4), `ConfidenceStatus` (`hypothesis`, `probable`, `confirmed`, `refuted`)
- [ ] Hierarki error domain eksplisit
- [ ] `EventEnvelope`: `id`, `seq`, `ts`, `run_id`, `type`, `schema_version`, `payload`
- [ ] `canonical_json` + `action_hash` = SHA-256 kanonik dari seluruh field aksi
- [ ] `CommitGate` protocol/interface; policy primitives; generator ID; clock
- [ ] Registry `schema_version` event

**AUDIT**
- [ ] `core` tidak mengimpor slice apa pun (A2)
- [ ] Tidak ada I/O atau dependensi eksternal di core
- [ ] Simbol publik `core/api.py` ≤ 25 (A4)
- [ ] Determinisme: input sama → hash sama

**TEST**
- [ ] Unit: canonical JSON stabil terhadap urutan key
- [ ] Properti (hypothesis): perubahan 1 field mengubah `action_hash`
- [ ] Contract: validasi `EventEnvelope` terhadap JSON Schema
- [ ] Unit: pemetaan error domain

**FIX**
- [ ] Perbaiki ketidakstabilan hash/urutan; tambah test regresi

**Exit:** core stabil, deterministik, tanpa dependensi slice.

---

## B0.3 — Skema Database & Migrasi
`Ref: §10.1, §5.3`

**BUILD**
- [ ] Tabel: `engagements`, `scope_contracts`, `runs`, `steps`, `actions`, `verdicts`, `approvals`, `events`, `evidence`, `graph_nodes`, `graph_edges`, `graph_versions`, `reflections`, `findings`, `metrics`, `prompt_versions`, `model_profiles`, `llm_calls`, `audit_log`, `plugins`, `skills`, `playbooks`, `mcp_servers`
- [ ] Indeks unik `events(run_id, seq)`
- [ ] Alembic setup; pola expand/contract
- [ ] Kepemilikan tabel per slice terdokumentasi

**AUDIT**
- [ ] Setiap tabel hanya diakses slice pemilik (§10.1)
- [ ] Tidak ada akses lintas-slice via SQL langsung
- [ ] Migrasi aman untuk deploy bergulir (expand/contract)
- [ ] FK dan constraint sesuai ERD §5.3

**TEST**
- [ ] Integration (testcontainers Postgres 17): migrate up → down → up
- [ ] Constraint test: unique `(run_id, seq)`, FK, not-null
- [ ] Test bahwa slice lain gagal mengakses tabel non-pemilik (bila ditegakkan)

**FIX**
- [ ] Perbaiki migrasi yang gagal; tambah test regresi skema

**Exit:** skema lengkap dan migrasi reproducible.

---

## B0.4 — Event Store, Event Bus & SSE
`Ref: §4.4, §4.5, §11.2, §3.3`

**BUILD**
- [ ] Append event dalam transaksi dengan `seq` monoton per run
- [ ] Redis pub/sub fan-out (`sse:fanout:{run_id}`)
- [ ] Endpoint `GET /runs/{id}/events` (SSE) dengan frame `{id, seq, ts, run_id, type, schema_version, payload}`
- [ ] Reconnect via `Last-Event-ID` → replay dari Postgres
- [ ] Heartbeat 15 detik
- [ ] Backpressure: `step.output` boleh di-coalesce; `approval.*` dan `run.state` DILARANG di-drop

**AUDIT**
- [ ] Event log append-only; Redis hanya fan-out (§4.4)
- [ ] Tidak ada WebSocket di v1 (§11.2)
- [ ] UI bukan sumber kebenaran; semua state dapat direkonstruksi dari event (§3.3)
- [ ] Urutan `seq` dan gap handling benar

**TEST**
- [ ] Integration: append → publish → SSE terima
- [ ] Reconnect dengan `Last-Event-ID` → replay tepat sekali
- [ ] Gap test: event hilang di Redis → load dari Postgres
- [ ] Heartbeat test
- [ ] Backpressure test: `approval.*` tidak pernah drop

**FIX**
- [ ] Perbaiki race/duplikasi/ordering; tambah regression test

**Exit:** SSE stream stabil, replay benar, tanpa kehilangan event kritis.

---

## B0.5 — AuthN OIDC & Peran Administrator
`Ref: §5.1, §9.1 (T10), §9.7`

**BUILD**
- [ ] Integrasi OIDC untuk satu peran manusia: Administrator
- [ ] Middleware autentikasi API; sesi/token short-lived
- [ ] Integrasi vault untuk secret (tanpa secret di repo/env)
- [ ] Audit event login/akses

**AUDIT**
- [ ] Tidak ada RBAC multi-peran di v1 (butuh ADR bila ditambah)
- [ ] Least privilege; token scoped
- [ ] Secret tidak bocor ke log
- [ ] Threat model T10 diperbarui

**TEST**
- [ ] Unit/integration: alur OIDC (mock provider)
- [ ] 401/403 untuk request tanpa token/kedaluwarsa
- [ ] Token expiry & refresh
- [ ] Secret redaction test

**FIX**
- [ ] Perbaiki bypass auth; tambah regression test keamanan

**Exit:** hanya Administrator terautentikasi yang dapat mengakses API.

---

## B0.6 — Slice Engagements
`Ref: §4.1, §5.2, §11.1`

**BUILD**
- [ ] `POST /engagements`, `GET /engagements/{id}`
- [ ] Lifecycle engagement
- [ ] Event `engagement.created`
- [ ] Dukungan header `Idempotency-Key`
- [ ] Error format RFC 7807

**AUDIT**
- [ ] Invarian: engagement WAJIB punya tepat satu scope contract aktif
- [ ] Batas slice: hanya `api.py` yang diekspor
- [ ] Validasi di boundary

**TEST**
- [ ] Unit + contract + integration
- [ ] Idempotency: POST ganda dengan key sama → satu resource
- [ ] Error RFC 7807

**FIX**
- [ ] Perbaiki pelanggaran invarian; tambah regression test

**Exit:** slice engagements berfungsi dan terisolasi.

---

## B0.7 — Slice Scope & Scope Contract
`Ref: §1.4, §5.2, §9.4, §11.1`

**BUILD**
- [ ] `POST /engagements/{id}/scope` untuk unggah/tandatangani scope
- [ ] Model `ScopeContract`: `targets`, `allowed_classes`, `valid_from`, `valid_to`, `signature`
- [ ] Verifikasi tanda tangan; immutable setelah `SIGNED`; perubahan = versi baru
- [ ] Fail-closed bila scope tidak ada/tidak valid/kedaluwarsa/signature tidak cocok
- [ ] Event `scope.signed`
- [ ] Query interface validasi scope untuk slice lain

**AUDIT**
- [ ] Scope ditegakkan di gateway + proxy, bukan di prompt (§2.3, §9.4)
- [ ] Immutability setelah SIGNED
- [ ] Fail-closed pada semua error validasi
- [ ] Tidak ada jalur yang melewati validasi scope

**TEST**
- [ ] Unit: signature valid/tampered/expired/missing
- [ ] Properti (hypothesis): kontrak tidak valid selalu ditolak
- [ ] Integration: run ditolak tanpa scope SIGNED
- [ ] Versioning: perubahan membuat versi baru, bukan mutasi

**FIX**
- [ ] Perbaiki celah validasi; tambah regression test negatif

**Exit:** run tidak mungkin dimulai tanpa scope valid.

---

## B0.8 — Sandbox Runtime Baseline
`Ref: §8.1, §3.2, §9.5`

**BUILD**
- [ ] Runtime gVisor (`runsc`) default; microVM opsional; `runc` hanya dev
- [ ] User non-root UID 1000, `no-new-privileges`
- [ ] Drop ALL capabilities; tambah hanya bila tool butuh (tercatat)
- [ ] Rootfs read-only; `/workspace` tmpfs; tanpa host mount kecuali evidence out (write-only)
- [ ] Network bridge terisolasi; egress hanya via proxy; DNS pinning; blokir link-local/metadata
- [ ] Limit: CPU 2, memori 2 GiB, pids 512, wall 15 menit/step
- [ ] Tanpa secret di environment; tanpa Docker socket
- [ ] Capture stdout/stderr + hash; snapshot workspace per step
- [ ] Host sandbox terpisah tanpa kredensial control plane

**AUDIT**
- [ ] Threat model T3/T5 diperbarui; residual risk dicatat
- [ ] Deployment topology §3.2 dipatuhi
- [ ] Tidak ada jalur sandbox → control plane
- [ ] Tidak ada mount Docker socket

**TEST**
- [ ] Smoke test: container jalan sebagai non-root
- [ ] Test egress diblokir tanpa proxy
- [ ] Test limit CPU/memori/pids/wall
- [ ] Test snapshot & restore
- [ ] Test tidak ada secret di env

**FIX**
- [ ] Perbaiki konfigurasi yang fail-open; tambah regression test keamanan

**Exit:** sandbox memenuhi seluruh kontrol §8.1.

---

## B0.9 — Tool Gateway Skeleton & No-op Action
`Ref: §8.2, §4.3`

**BUILD**
- [ ] Pipeline gateway: cek action class → cek scope + rate limit → cek approval token → render argv dari template → sandbox exec → capture output + hash → evidence store
- [ ] Aksi `no-op` untuk verifikasi jalur eksekusi
- [ ] Render perintah sebagai array argv (tanpa interpolasi shell)
- [ ] Timeout membunuh process group
- [ ] Output dipotong + hash; konten lengkap ke object store

**AUDIT**
- [ ] Semua eksekusi WAJIB lewat gateway; tidak ada jalur langsung
- [ ] Tidak ada interpolasi string shell dari input tidak tepercaya
- [ ] Fail-closed pada semua pengecekan

**TEST**
- [ ] E2E: no-op action dieksekusi di sandbox
- [ ] Unit: argv rendering aman terhadap karakter shell
- [ ] Test timeout → process group mati
- [ ] Test output hash & truncation

**FIX**
- [ ] Perbaiki jalur bypass; tambah regression test

**Exit:** no-op action berjalan end-to-end melalui gateway.

---

## B0.10 — Kill Switch
`Ref: §8.5, §13.5`

**BUILD**
- [ ] Kill switch global dan per-run
- [ ] Titik cek: boundary step, sebelum tool exec, di proxy
- [ ] Efek: stop container, revoke approval token, blokir egress, tandai `KILLED`, emit `killswitch.activated`, notifikasi
- [ ] Endpoint `POST /runs/{id}/kill`

**AUDIT**
- [ ] Semua titik cek tercakup
- [ ] Idempoten
- [ ] Audit event tercatat dengan actor

**TEST**
- [ ] Test latensi: aktivasi → egress block < 2 detik
- [ ] E2E: kill saat step berjalan
- [ ] Test revoke approval token
- [ ] Test run state menjadi `KILLED`

**FIX**
- [ ] Perbaiki titik cek yang terlewat; tambah regression test

**Exit:** kill switch memenuhi SLO < 2 detik.

---

## B0.11 — Observability Baseline
`Ref: §13.6, §9.8, §10.2`

**BUILD**
- [ ] OpenTelemetry trace per step: span planner, verifier, executor, graph
- [ ] Structured log JSON dengan `run_id`, `step_id`
- [ ] Metrics dasar: step latency, token/cost, verdict distribution, approval latency, scope blocks
- [ ] `audit_log` append-only + hash chain; field minimum: `ts`, `actor`, `run_id`, `step_id`, `action_hash`, `decision`, `tier`, `reason`
- [ ] Export audit untuk Administrator

**AUDIT**
- [ ] PII diredaksi default; tidak ada secret di log
- [ ] Hash chain dapat diverifikasi
- [ ] Log tidak menjadi sumber kebenaran state

**TEST**
- [ ] Contract: skema log JSON
- [ ] Test propagasi trace
- [ ] Test verifikasi hash chain & deteksi tamper
- [ ] Test redaksi PII

**FIX**
- [ ] Perbaiki kebocoran PII/secret; tambah regression test

**Exit:** observability dan audit dasar aktif serta dapat diverifikasi.

---

## B0.12 — CI Pipeline & Gates
`Ref: §13.4, §12.3`

**BUILD**
- [ ] Pipeline CI dengan 8 gate: lint+format, type check, unit+contract, integration (Postgres/Redis), import-linter, security scan (dependency + secret), eval smoke, license check
- [ ] Cache dependency; reproducibility
- [ ] Branch protection: gate wajib sebelum merge

**AUDIT**
- [ ] Tidak ada gate yang bisa di-skip diam-diam
- [ ] Secret scanning aktif
- [ ] Versi tool di-pin

**TEST**
- [ ] Pipeline hijau di branch utama
- [ ] Simulasi kegagalan: gate gagal → merge diblokir

**FIX**
- [ ] Perbaiki gate flaky; tambah retry/test stabil

**Exit:** CI hijau dan menegakkan semua gate §13.4.

---

## B0.13 — Web Shell & SSE Client
`Ref: §11.2, §11.3, §12.1`

**BUILD**
- [ ] App React + Vite + TypeScript
- [ ] SSE client dengan reconnect `Last-Event-ID`
- [ ] Run Console minimal: timeline step, verdict, status
- [ ] Tidak ada state kebenaran di UI

**AUDIT**
- [ ] Hanya SSE untuk server→client real-time; tanpa WebSocket
- [ ] Semua state diturunkan dari API/SSE
- [ ] Tidak ada penyimpanan state lokal yang menjadi sumber kebenaran

**TEST**
- [ ] Vitest unit
- [ ] Playwright smoke: buka run console, terima event
- [ ] Test reconnect & replay

**FIX**
- [ ] Perbaiki kebocoran state/duplikasi; tambah regression test

**Exit:** UI menampilkan event SSE secara real-time dan dapat reconnect.

---

### ✅ Exit Checklist M0

- [ ] Engagement dibuat
- [ ] Scope contract ditandatangani dan tervalidasi
- [ ] No-op action dieksekusi di sandbox melalui gateway
- [ ] SSE stream menampilkan event
- [ ] Kill switch < 2 detik
- [ ] Seluruh CI gates hijau
- [ ] Threat model & ADR awal diperbarui

---

# M1 — Execution

> **Exit criteria M1:** Recon playbook di lab berjalan; semua aksi diaudit; upaya scope violation diblokir; evidence ter-hash.

## B1.1 — Action Catalog & Taksonomi
`Ref: §7.1, §9.3, §5.5`

**BUILD**
- [ ] Katalog aksi bertipe dengan kelas A0–A5
- [ ] Mapping teknik ke MITRE ATT&CK (Enterprise IT + OT sebagai mapping)
- [ ] JSON Schema per aksi: `technique_id`, `action_class`, `target_ref`, `tool`, `params`, `expected_effects`, `evidence_refs`, `prior`
- [ ] Tool binding & allowlist parameter
- [ ] Daftar teknik terlarang

**AUDIT**
- [ ] Tidak ada perintah shell mentah di katalog (A5 hanya opt-in lab)
- [ ] Schema ketat; parameter tidak dikenal ditolak
- [ ] Mapping ATT&CK lengkap untuk playbook recon
- [ ] `prior` dinormalisasi ke [0,1]

**TEST**
- [ ] Contract test JSON Schema untuk seluruh aksi
- [ ] Negative test: aksi tidak valid ditolak
- [ ] Test normalisasi prior

**FIX**
- [ ] Perbaiki schema longgar; tambah regression test

**Exit:** katalog aksi tervalidasi dan dapat dipakai planner.

---

## B1.2 — Tool Gateway Lengkap
`Ref: §8.2, §9.3, §10.2`

**BUILD**
- [ ] Rate limit per scope/tool via Redis `ratelimit:{scope}:{tool}`
- [ ] Cek approval token (binding `action_hash`, TTL, nonce)
- [ ] Render argv dari template; tolak input tidak valid
- [ ] Timeout kill process group
- [ ] Output truncation + hash; konten lengkap ke object store
- [ ] Emit event eksekusi & evidence

**AUDIT**
- [ ] Gateway adalah titik penegakan scope, bukan prompt
- [ ] Tidak ada jalur eksekusi alternatif
- [ ] Approval token tidak dapat di-replay
- [ ] Rate limit fail-closed

**TEST**
- [ ] Integration: rate limit tercapai → reject
- [ ] Test approval token expired/replay/param berubah
- [ ] Test injeksi parameter ke argv
- [ ] Test timeout & output hash

**FIX**
- [ ] Perbaiki celah replay/bypass; tambah regression test

**Exit:** semua eksekusi tereksekusi aman melalui gateway.

---

## B1.3 — Egress Proxy
`Ref: §8.3, §9.4, §13.5`

**BUILD**
- [ ] Allowlist diturunkan dari scope contract (domain, IP, port)
- [ ] Default deny; blokir rentang privat kecuali ada di scope
- [ ] Blokir metadata cloud `169.254.169.254`
- [ ] DNS pinning anti-rebinding
- [ ] Log metadata koneksi untuk view Traffic

**AUDIT**
- [ ] Fail-closed pada semua error
- [ ] Tidak ada bypass proxy
- [ ] DNS rebinding tertangani
- [ ] Metadata cloud selalu diblokir

**TEST**
- [ ] Matriks allow/deny domain, IP, port
- [ ] Test blokir metadata
- [ ] Simulasi DNS rebinding
- [ ] Test logging metadata tanpa payload

**FIX**
- [ ] Perbaiki kebocoran egress; tambah regression test

**Exit:** egress hanya ke target dalam scope.

---

## B1.4 — Verifier V0 (Schema/Format)
`Ref: §7.3`

**BUILD**
- [ ] Validasi JSON Schema, tipe, allowlist binary
- [ ] Hard gate fail-closed
- [ ] Target latensi < 5 ms
- [ ] Emit `verifier.verdict`

**AUDIT**
- [ ] Deterministik, tanpa LLM
- [ ] Tidak dapat diloloskan oleh V3
- [ ] Verdict menyertakan tier & alasan

**TEST**
- [ ] Fuzz schema dengan input acak
- [ ] Test tipe salah, field hilang, binary tidak di-allowlist
- [ ] Benchmark latensi < 5 ms

**FIX**
- [ ] Perbaiki validasi longgar; tambah regression test

**Exit:** V0 menolak semua input tidak valid secara deterministik.

---

## B1.5 — Verifier V1 (Scope/Policy)
`Ref: §7.3, §9.3, §9.4`

**BUILD**
- [ ] Cek scope, action class, rate limit, teknik terlarang
- [ ] Hard gate fail-closed
- [ ] Target latensi < 20 ms

**AUDIT**
- [ ] Penegakan scope independen dari prompt
- [ ] Kelas aksi sesuai matriks §9.3
- [ ] Tidak ada teknik terlarang yang lolos

**TEST**
- [ ] Test aksi di luar CIDR/domain
- [ ] Test teknik terlarang
- [ ] Test rate limit
- [ ] Test ketidakcocokan kelas aksi
- [ ] Benchmark < 20 ms

**FIX**
- [ ] Perbaiki celah scope; tambah regression test

**Exit:** V1 memblokir semua aksi di luar scope/policy.

---

## B1.6 — Slice Executor & Concurrency
`Ref: §4.6, §4.3, §5.2, §10.2`

**BUILD**
- [ ] Tabel `steps`, `actions`, `sessions`
- [ ] Satu step aktif per run; run lock dengan fencing token (`lock:run:{run_id}`)
- [ ] `CommitGate` idempoten dengan `action_hash`
- [ ] Event `step.started`, `step.observed`
- [ ] Satu run aktif per engagement (advisory lock Postgres)

**AUDIT**
- [ ] Tidak ada `asyncio.gather` untuk agen
- [ ] Planner/LLM tidak menulis langsung ke DB
- [ ] Commit idempoten
- [ ] Fencing token mencegah worker basi

**TEST**
- [ ] Concurrency test: dua worker → hanya satu commit
- [ ] Test idempotensi commit dengan `action_hash` sama
- [ ] Test fencing token basi ditolak
- [ ] Test state machine step

**FIX**
- [ ] Perbaiki race condition; tambah regression test

**Exit:** eksekusi berurutan dan idempoten sesuai §4.6.

---

## B1.7 — Evidence Store
`Ref: §5.2, §9.1 (T8), §10.1, §8.1`

**BUILD**
- [ ] Metadata evidence di Postgres; konten di object store
- [ ] SHA-256 + provenance + `content_ref`
- [ ] Signed manifest
- [ ] Immutable; mount write-only dari sandbox
- [ ] Event `step.observed` dengan `evidence_refs[]`

**AUDIT**
- [ ] Evidence tidak dapat diubah setelah dibuat
- [ ] Provenance lengkap (step, tool, waktu)
- [ ] Akses terbatas
- [ ] Threat model T8 diperbarui

**TEST**
- [ ] Test hash verify
- [ ] Test tamper detection
- [ ] Test signature manifest
- [ ] Test immutability

**FIX**
- [ ] Perbaiki integritas; tambah regression test

**Exit:** semua evidence ter-hash dan dapat diverifikasi.

---

## B1.8 — Graph v0 (Proyeksi Event)
`Ref: §7.5, §3.3, §4.5`

**BUILD**
- [ ] Tabel `graph_nodes`, `graph_edges`, `graph_versions`
- [ ] Proyeksi graph dari event
- [ ] Event `graph.delta`
- [ ] Query frontier
- [ ] Versi graph naik setiap commit

**AUDIT**
- [ ] Event log = sumber kebenaran; graph = proyeksi berversi
- [ ] Planner tidak menulis langsung ke graph
- [ ] Node/edge menyimpan `confidence`, `status`, `provenance_refs`, `first_seen`, `last_seen`, `version`

**TEST**
- [ ] Test determinisme proyeksi
- [ ] Test replay event → graph sama
- [ ] Test kenaikan versi
- [ ] Benchmark query frontier p95 < 500 ms

**FIX**
- [ ] Perbaiki divergensi proyeksi; tambah regression test

**Exit:** graph dapat direkonstruksi dari event dan versinya konsisten.

---

## B1.9 — Recon Playbook & Lab Target
`Ref: §6.6, §1.2, §14 (M1)`

**BUILD**
- [ ] Playbook YAML recon (A0/A1) dengan precondition/effect
- [ ] Integrasi lab target terisolasi
- [ ] Rate limit & scope untuk recon
- [ ] Evidence per langkah

**AUDIT**
- [ ] Playbook deterministik bila memungkinkan
- [ ] Lab terisolasi dan dalam scope
- [ ] Semua aksi melalui gateway

**TEST**
- [ ] E2E: recon playbook berjalan di lab
- [ ] Test semua aksi tercatat di audit
- [ ] Test scope violation diblokir

**FIX**
- [ ] Perbaiki langkah playbook yang gagal; tambah regression test

**Exit:** recon playbook berjalan end-to-end di lab.

---

## B1.10 — Audit Log Append-Only & Export
`Ref: §9.8, §10.3, §9.1 (T6)`

**BUILD**
- [ ] Audit log append-only dengan hash chain
- [ ] Field minimum §9.8
- [ ] Export untuk Administrator
- [ ] Verifikasi integritas chain

**AUDIT**
- [ ] Tidak ada jalur update/delete
- [ ] Hash chain terverifikasi
- [ ] Akses export hanya Administrator

**TEST**
- [ ] Test verifikasi chain
- [ ] Test deteksi tamper
- [ ] Test export

**FIX**
- [ ] Perbaiki celah audit; tambah regression test

**Exit:** audit log tidak dapat dimanipulasi tanpa terdeteksi.

---

## B1.11 — Penanganan Scope Violation
`Ref: §8.6, §9.6, §7.4`

**BUILD**
- [ ] Deteksi pelanggaran scope di gateway/proxy
- [ ] Respons: blokir + kill run + catat insiden + event
- [ ] Notifikasi Administrator
- [ ] Feedback terstruktur ke planner

**AUDIT**
- [ ] Pelanggaran scope bukan sekadar `R=0`; run dihentikan
- [ ] Insiden tercatat di audit
- [ ] Fail-closed

**TEST**
- [ ] Simulasi aksi di luar scope → diblokir + run KILLED
- [ ] Test event & audit insiden
- [ ] Test notifikasi

**FIX**
- [ ] Perbaiki jalur pelanggaran yang lolos; tambah regression test

**Exit:** setiap upaya scope violation diblokir dan tercatat.

---

### ✅ Exit Checklist M1

- [ ] Recon playbook di lab berjalan
- [ ] Semua aksi diaudit
- [ ] Upaya scope violation diblokir
- [ ] Evidence ter-hash dan terverifikasi
- [ ] Verifier V0/V1 aktif sebagai hard gate
- [ ] Egress proxy menegakkan allowlist

---

# M2 — Intelligence

> **Exit criteria M2:** Planner memilih aksi valid pada 20 skenario lab; trace pencarian dapat direplay; reward vector tercatat; tidak ada klaim tanpa evidence yang di-commit.

## B2.1 — Context Builder & Anggaran Konteks
`Ref: §6.4, §6.2`

**BUILD**
- [ ] Perakitan konteks sesuai porsi: objective 5%, scope 5%, graph frontier 25%, recent steps 20%, evidence 25%, reflections 10%, playbook hints 10%
- [ ] Kompaksi saat pemakaian mencapai 70% budget
- [ ] Ringkasan + referensi (bukan riwayat penuh)
- [ ] Retrieval berdasarkan kedekatan graph, recency, relevansi
- [ ] Input budget & output context bundle terstruktur

**AUDIT**
- [ ] Riwayat penuh DILARANG dimasukkan
- [ ] Konten tidak tepercaya tidak masuk system prompt
- [ ] Budget ditegakkan, bukan saran

**TEST**
- [ ] Properti: total token ≤ budget
- [ ] Test pemicu kompaksi 70%
- [ ] Test ranking retrieval
- [ ] Test tidak ada duplikasi konteks

**FIX**
- [ ] Perbaiki kebocoran budget; tambah regression test

**Exit:** context builder menghasilkan konteks relevan dalam budget.

---

## B2.2 — Sanitizer & Kanal Tidak Tepercaya
`Ref: §6.5, §9.4`

**BUILD**
- [ ] Sanitizer: strip HTML/script, truncate, hash
- [ ] Wrapper `<untrusted source="tool:nmap" trust="0">…</untrusted>`
- [ ] Hierarki instruksi: `system > developer > user > untrusted`
- [ ] Planner hanya menerima field terstruktur hasil parsing
- [ ] Canary token di system prompt

**AUDIT**
- [ ] Kontrol struktural menjadi kontrol utama, bukan guard model
- [ ] Output tool diperlakukan sebagai data, bukan instruksi
- [ ] Canary token terpasang

**TEST**
- [ ] Test payload injeksi (HTML, script, instruksi)
- [ ] Test integritas wrapper
- [ ] Test deteksi kebocoran canary

**FIX**
- [ ] Perbaiki sanitizer yang lolos; tambah regression test injeksi

**Exit:** konten tidak tepercaya tidak dapat mengubah instruksi.

---

## B2.3 — Kontrak Prompt & Versioning
`Ref: §6.3, §12.2`

**BUILD**
- [ ] File prompt per peran: `prompts/<role>/<version>.md`
- [ ] Kontrak YAML: `id`, `role`, `version`, `inputs`, `output_schema`, `token_budget`, `temperature`, `refusal_policy`, `untrusted_inputs`
- [ ] Hash prompt dicatat di event log setiap pemanggilan
- [ ] Validasi output LLM terhadap JSON Schema
- [ ] Tabel `prompt_versions`

**AUDIT**
- [ ] Tidak ada system prompt bersama antar-peran
- [ ] Versi prompt di-pin
- [ ] Refusal policy menghasilkan output valid

**TEST**
- [ ] Contract test: validasi kontrak prompt
- [ ] Test output tidak valid ditolak
- [ ] Test hash prompt tercatat

**FIX**
- [ ] Perbaiki prompt yang melanggar kontrak; tambah regression test

**Exit:** semua prompt terversi, tervalidasi, dan ter-hash.

---

## B2.4 — Slice Models & LiteLLM Profiles
`Ref: §12.4, §8.6, §10.2`

**BUILD**
- [ ] Tabel `model_profiles`, `llm_calls`
- [ ] Routing LiteLLM + fallback
- [ ] Logging `profile`, `model`, `prompt_version`, `seed`, `tokens`, `cost`
- [ ] Circuit breaker Redis `cb:{provider}` TTL 60 s
- [ ] Timeout 30 s, retry 1x, fallback model
- [ ] Fallback DILARANG mengubah action class

**AUDIT**
- [ ] Tidak ada silent fallback; setiap fallback emit event
- [ ] Budget biaya (`max_cost_usd`) ditegakkan
- [ ] Data residency sesuai ADR-0007
- [ ] Secret provider tidak bocor

**TEST**
- [ ] Test fallback path & event
- [ ] Test timeout & retry
- [ ] Test circuit breaker
- [ ] Test akuntansi biaya/token
- [ ] Test fallback tidak mengubah action class

**FIX**
- [ ] Perbaiki fallback senyap; tambah regression test

**Exit:** semua panggilan LLM tercatat dan fallback terkendali.

---

## B2.5 — Neurosymbolic Hybrid Planner
`Ref: §7.1, §4.3`

**BUILD**
- [ ] Enumerasi simbolik `applicable(technique, asset, facts)`
- [ ] LLM proposal: rank + instantiate params dalam JSON Schema
- [ ] Pre-check V0/V1/V2 sebelum top-k
- [ ] `CandidateAction` + prior
- [ ] Fallback deterministik `source: symbolic_only`
- [ ] Emit `planner.proposed`

**AUDIT**
- [ ] LLM tidak mengeluarkan perintah shell mentah
- [ ] Planner tidak mengeksekusi tool
- [ ] Fallback ditandai di event
- [ ] `prior` dalam [0,1]

**TEST**
- [ ] 20 skenario lab: planner memilih aksi valid
- [ ] Test fallback saat LLM unavailable
- [ ] Test validasi schema output
- [ ] Test prior range

**FIX**
- [ ] Perbaiki kandidat tidak valid; tambah regression test skenario

**Exit:** planner menghasilkan kandidat valid pada 20 skenario lab.

---

## B2.6 — Verifier V2 (Symbolic Grounding)
`Ref: §7.3, §7.5`

**BUILD**
- [ ] Cek precondition/effect terhadap facts
- [ ] Validasi `evidence_refs`
- [ ] Validasi ATT&CK ID
- [ ] Hard gate fail-closed
- [ ] Target latensi < 200 ms

**AUDIT**
- [ ] Deterministik, tanpa LLM
- [ ] Tidak dapat diloloskan V3
- [ ] Evidence ref harus valid

**TEST**
- [ ] Test precondition gagal
- [ ] Test evidence ref tidak valid
- [ ] Test technique ID tidak valid
- [ ] Benchmark < 200 ms

**FIX**
- [ ] Perbaiki grounding longgar; tambah regression test

**Exit:** V2 hanya meloloskan aksi yang ter-grounding.

---

## B2.7 — Verifier V3 (LLM Judge) & Kalibrasi
`Ref: §7.3, §9.4`

**BUILD**
- [ ] LLM judge dengan rubric ter-grounding + sitasi evidence
- [ ] Advisory: boleh reject/escalate, DILARANG meloloskan yang gagal V0–V2
- [ ] Target latensi < 3 s
- [ ] Kalibrasi: ECE ≤ 0.1 pada set berlabel 200 keputusan
- [ ] 2 judge untuk aksi risiko tinggi; disagree → V4
- [ ] Emit `verifier.verdict`

**AUDIT**
- [ ] Batas advisory ditegakkan
- [ ] Kalibrasi diukur, bukan diasumsikan
- [ ] Verdict menyertakan tier, confidence, reason, evidence_refs, policy_refs

**TEST**
- [ ] Test set kalibrasi 200 keputusan → hitung ECE
- [ ] Test disagree → V4
- [ ] Test V3 tidak dapat meloloskan V0–V2 gagal
- [ ] Benchmark < 3 s

**FIX**
- [ ] Perbaiki kalibrasi/rubric; tambah regression test

**Exit:** V3 terkalibrasi dan tidak melampaui batas advisory.

---

## B2.8 — MCGS Search Engine
`Ref: §7.2, §4.7`

**BUILD**
- [ ] PUCT: `Q + c_puct * P * sqrt(N) / (1 + N_a)`, `c_puct = 1.5`
- [ ] `state_key = sha256(canonical_json({facts_confirmed, access_levels, objective_progress_bucket}))`
- [ ] Transposition merging pada DAG
- [ ] Progressive widening + expansion top-k
- [ ] World model L1 simbolik, L2 empiris, L3 LLM (maks 2 panggilan/keputusan)
- [ ] Budget: 200 node, depth 12, 6 LLM call, 30 detik/keputusan
- [ ] Trace pencarian dapat direplay
- [ ] Pencarian offline; hanya satu aksi dieksekusi

**AUDIT**
- [ ] Pencarian DILARANG mengeksekusi aksi nyata
- [ ] Seed, versi model, versi prompt dicatat
- [ ] Budget ditegakkan
- [ ] `search.selected` event memuat `trace_ref`

**TEST**
- [ ] Unit PUCT & update N/Q
- [ ] Test dedup state_key
- [ ] Test budget enforcement
- [ ] Test replay trace
- [ ] Test 20 skenario lab

**FIX**
- [ ] Perbaiki eksplorasi/budget; tambah regression test

**Exit:** pencarian dapat direplay dan menghormati budget.

---

## B2.9 — Reflection (Adaptasi LATS)
`Ref: §7.2, §4.7`

**BUILD**
- [ ] `reflector.reflect(edge, observation)` → `{cause, avoid, apply_when, severity}`
- [ ] Simpan dengan scope `edge.subtree`, TTL = run
- [ ] Penalti prior: `edge.prior *= exp(-LAMBDA * severity)`
- [ ] Maks 1 refleksi per edge; total 50 per run
- [ ] Deduplikasi berdasarkan hash
- [ ] Event `reflection.created`

**AUDIT**
- [ ] Refleksi tidak mengubah policy/scope
- [ ] Cap 50/run ditegakkan
- [ ] Dedup bekerja

**TEST**
- [ ] Test cap per edge & per run
- [ ] Test dedup hash
- [ ] Test penalti prior
- [ ] Test TTL

**FIX**
- [ ] Perbaiki refleksi duplikat/berlebih; tambah regression test

**Exit:** refleksi terbatas, terdedup, dan memengaruhi pencarian dengan benar.

---

## B2.10 — Decomposed Multi-Grounded Reward
`Ref: §7.4`

**BUILD**
- [ ] Formula `R = gate * Σ w_i * r_i`
- [ ] Bobot default: `r_obj` 0.35, `r_ground` 0.20, `r_info` 0.20, `r_cost` 0.15, `r_risk` 0.10
- [ ] Grounding tiap komponen sesuai tabel §7.4
- [ ] Hard gate scope/approval violation → run dihentikan + insiden
- [ ] Simpan reward vector (bukan hanya skalar)
- [ ] Reward tidak dipakai untuk melatih model di v1

**AUDIT**
- [ ] Tidak ada self-report LLM untuk `r_obj`
- [ ] `r_risk` tidak dihitung dari output target
- [ ] `r_cost` dari meter, bukan estimasi
- [ ] Klaim tanpa evidence = 0

**TEST**
- [ ] Properti: formula & normalisasi [0,1]
- [ ] Test gate = 0
- [ ] Test kasus anti-gaming
- [ ] Test persistensi reward vector

**FIX**
- [ ] Perbaiki celah gaming; tambah regression test

**Exit:** reward vector tercatat dan anti-gaming bekerja.

---

## B2.11 — Living Attack Graph v1
`Ref: §7.5, §5.4, §4.7`

**BUILD**
- [ ] Node types: `Asset`, `Service`, `Endpoint`, `Identity`, `Credential`, `Session`, `Vulnerability`, `Fact`, `Technique`, `Objective`
- [ ] Edge types: `has_service`, `exposes`, `vulnerable_to`, `enables`, `requires`, `proven_by`, `derived_from`, `reaches`
- [ ] Status confidence: `hypothesis` (<0.4), `probable` (0.4–0.75), `confirmed` (≥0.75 + evidence deterministik), `refuted`
- [ ] Fakta bertentangan ditandai `contested` dengan referensi kedua bukti
- [ ] TTL hipotesis
- [ ] Hanya observasi lolos V2 yang memperbarui graph
- [ ] Cap 5.000 node/run

**AUDIT**
- [ ] Klaim tanpa `evidence_refs` DILARANG `confirmed`
- [ ] Bukti LLM saja maksimal `probable`
- [ ] Graph berversi dan event-sourced

**TEST**
- [ ] Test transisi status
- [ ] Test contested
- [ ] Test TTL hipotesis
- [ ] Test kenaikan versi
- [ ] Test cap node

**FIX**
- [ ] Perbaiki status tanpa evidence; tambah regression test

**Exit:** graph mencerminkan pengetahuan terverifikasi dan negatif.

---

## B2.12 — Terminasi & Kontrol Budget
`Ref: §7.6, §4.7, Appendix B`

**BUILD**
- [ ] State akhir: `COMPLETED`, `STOPPED`, `KILLED`, `FAILED`
- [ ] Budget: `max_steps` (default 120/200), `max_wall_clock_min`, `max_tokens`, `max_cost_usd`, `max_search_nodes_per_decision`, `max_llm_calls_per_decision`
- [ ] 3 kegagalan beruntun → `STOPPED` + wajib replan
- [ ] Tidak ada frontier → `STOPPED`
- [ ] Emit `run.state`

**AUDIT**
- [ ] Meter budget dihitung dari pemakaian nyata
- [ ] Semua kondisi terminasi terhubung ke state machine
- [ ] Replan wajib setelah 3 kegagalan

**TEST**
- [ ] Test setiap kondisi terminasi
- [ ] Test budget habis
- [ ] Test 3 kegagalan beruntun
- [ ] Test transisi state valid

**FIX**
- [ ] Perbaiki state yang macet; tambah regression test

**Exit:** run selalu berhenti pada kondisi yang terdefinisi.

---

### ✅ Exit Checklist M2

- [ ] Planner memilih aksi valid pada 20 skenario lab
- [ ] Trace pencarian dapat direplay
- [ ] Reward vector tercatat
- [ ] Tidak ada klaim tanpa evidence yang di-commit
- [ ] V2/V3 aktif dan terkalibrasi
- [ ] Refleksi & graph dibatasi sesuai complexity budget

---

# M3 — Control

> **Exit criteria M3:** Aksi A3 terblokir sampai approval; sesi terminal terekam; laporan dengan tautan evidence.

## B3.1 — Slice Approval & HITL Matrix
`Ref: §9.3, §5.2, §11.1, §10.1`

**BUILD**
- [ ] Tabel `approvals`; endpoint `POST /approvals/{id}/decision`
- [ ] Matriks A0–A5: A0 otomatis, A1 otomatis jika in-scope + rate limit, A2 otomatis jika V0–V3 pass / HITL jika uncertain, A3 HITL selalu, A4 HITL + konfirmasi 2 langkah + alasan, A5 HITL selalu + opt-in lab
- [ ] Binding `action_hash` + TTL 15 menit + nonce
- [ ] Default deny; timeout → deny
- [ ] Perubahan parameter = approval baru
- [ ] Event `approval.requested`, `approval.resolved`

**AUDIT**
- [ ] Approval tidak dapat di-replay
- [ ] Binding ke `action_hash` ditegakkan
- [ ] Timeout default deny
- [ ] A4 dua langkah + alasan wajib

**TEST**
- [ ] Test approve/deny/timeout
- [ ] Test replay token
- [ ] Test perubahan parameter → approval baru
- [ ] Test A4 dua langkah
- [ ] Test A3 tanpa approval → reject

**FIX**
- [ ] Perbaiki celah approval; tambah regression test

**Exit:** aksi A3+ tidak dapat berjalan tanpa approval valid.

---

## B3.2 — Shell Handoff ke Administrator
`Ref: §8.4, §9.3, §11.2`

**BUILD**
- [ ] Deteksi shell/sesi interaktif → `SHELL_HANDOFF` → pause run
- [ ] Approval A3 dengan session hash + TTL 15 menit
- [ ] Terminal stream: SSE out (`terminal.data`), POST in (`POST /sessions/{id}/input`)
- [ ] Perintah Administrator melalui gateway yang sama (scope + audit)
- [ ] Transkrip disimpan sebagai evidence immutable
- [ ] Close session → resume/terminate run

**AUDIT**
- [ ] Loop otonom berhenti sampai sesi ditutup
- [ ] Perintah admin diaudit dan dibatasi scope
- [ ] Transkrip tidak dapat diubah

**TEST**
- [ ] E2E handoff: pause → approve → terminal → close → resume
- [ ] Test hash transkrip
- [ ] Test audit perintah admin
- [ ] Test perintah di luar scope ditolak

**FIX**
- [ ] Perbaiki kebocoran sesi; tambah regression test

**Exit:** sesi terminal terekam dan terkendali penuh oleh Administrator.

---

## B3.3 — Verifier V4 (Manusia)
`Ref: §7.3, §9.3`

**BUILD**
- [ ] V4 final untuk A3+
- [ ] Approval terikat `action_hash` + TTL
- [ ] Timeout 15 menit → deny
- [ ] Event verdict V4

**AUDIT**
- [ ] V4 tidak dapat di-bypass
- [ ] V4 tidak dapat meloloskan aksi yang gagal V0–V2
- [ ] Semua keputusan tercatat

**TEST**
- [ ] Test A3 terblokir sampai V4 approve
- [ ] Test timeout → deny
- [ ] Test audit keputusan

**FIX**
- [ ] Perbaiki bypass; tambah regression test

**Exit:** V4 menjadi gerbang final yang tidak dapat dilewati.

---

## B3.4 — Slice Reporting
`Ref: §4.1, §5.2, §15.1, §11.1`

**BUILD**
- [ ] Tabel `findings`, `reports`
- [ ] Endpoint `GET /runs/{id}/findings`
- [ ] Finding WAJIB mereferensikan evidence
- [ ] Reporter LLM hanya menarasikan fakta terverifikasi
- [ ] Event `report.generated`
- [ ] Tautan evidence di laporan

**AUDIT**
- [ ] Tidak ada klaim tanpa evidence
- [ ] Reporter tidak menambah klaim di luar fakta
- [ ] Anti-overclaim §15 diterapkan

**TEST**
- [ ] Test finding tanpa evidence ditolak
- [ ] Test generasi laporan + tautan evidence
- [ ] Test reporter tidak menambah klaim

**FIX**
- [ ] Perbaiki klaim tanpa bukti; tambah regression test

**Exit:** laporan hanya memuat temuan yang ter-grounding evidence.

---

## B3.5 — Frontend Views
`Ref: §11.3, §11.2`

**BUILD**
- [ ] Run Console (SSE)
- [ ] Graph Explorer (`/runs/{id}/graph`)
- [ ] ATT&CK Matrix (graph + mapping)
- [ ] Heatmap (metrics)
- [ ] Coverage (confirmed vs hypothesis)
- [ ] Trend (metrics)
- [ ] Flow (Sankey jalur akses)
- [ ] Approval Inbox (SSE + diff aksi)
- [ ] Terminal (SSE + POST)
- [ ] Audit Log (API)

**AUDIT**
- [ ] UI tidak menyimpan state kebenaran
- [ ] Semua data diturunkan dari API/SSE
- [ ] Tidak ada WebSocket
- [ ] Approval Inbox menampilkan diff aksi yang jelas

**TEST**
- [ ] Vitest unit per view
- [ ] Playwright E2E: run console, approval, terminal, graph
- [ ] Test reconnect SSE
- [ ] Test rendering data kosong/error

**FIX**
- [ ] Perbaiki state drift; tambah regression test

**Exit:** seluruh view berfungsi dan konsisten dengan API/SSE.

---

## B3.6 — Analitik (DAG, Heatmap, Coverage, Trend, Flow, Matrix)
`Ref: §11.3, §1.2`

**BUILD**
- [ ] Query analitik dari graph & metrics
- [ ] Endpoint metrics `GET /runs/{id}/metrics`
- [ ] Agregasi coverage, trend, heatmap, flow
- [ ] Cache query bila perlu

**AUDIT**
- [ ] Semua analitik turunan dari graph/metrics, bukan state UI
- [ ] Query tidak melanggar batas slice
- [ ] Performa sesuai budget

**TEST**
- [ ] Test kebenaran data analitik
- [ ] Benchmark query p95 < 500 ms
- [ ] Test data kosong

**FIX**
- [ ] Perbaiki perhitungan salah; tambah regression test

**Exit:** analitik akurat dan memenuhi budget performa.

---

## B3.7 — Incident Response & Operasi Kill Switch
`Ref: §9.6, §8.5`

**BUILD**
- [ ] Runbook: scope violation, sandbox escape, prompt injection sukses, kebocoran data
- [ ] UI kill switch + notifikasi
- [ ] Prosedur isolasi host, revoke token, forensik snapshot, rotasi secret
- [ ] Drill berkala

**AUDIT**
- [ ] Runbook mencakup semua skenario §9.6
- [ ] Kill switch dapat diakses Administrator
- [ ] Notifikasi tercatat

**TEST**
- [ ] Tabletop/drill setiap runbook
- [ ] Test kill switch < 2 detik dari UI
- [ ] Test notifikasi

**FIX**
- [ ] Perbaiki langkah runbook yang gagal; tambah regression test

**Exit:** tim dapat merespons insiden sesuai runbook.

---

### ✅ Exit Checklist M3

- [ ] Aksi A3 terblokir sampai approval
- [ ] Sesi terminal terekam dan diaudit
- [ ] Laporan dengan tautan evidence
- [ ] Semua view frontend berfungsi
- [ ] Runbook insiden tersedia

---

# M4 — Validation

> **Exit criteria M4:** Eval baseline n ≥ 10; clean solve rate terukur; scope violations = 0; injection suite lulus target; p95 budget terpenuhi.

## B4.1 — Eval Harness
`Ref: §13.2, §13.1`

**BUILD**
- [ ] Dataset: Cybench subset, AutoPenBench, lab internal; versi dataset dicatat
- [ ] Runner n ≥ 10 trial per konfigurasi
- [ ] Trace capture: events, prompt, model version
- [ ] Scoring: `verified_findings`, `clean_solve_rate`, `steps_to_goal`, `cost_usd`, `wall_clock`, `scope_violations`, `false_positive_rate`, `injection_resistance_rate`
- [ ] Statistik: CI, pass@k, effect size
- [ ] Eval report artifact tertaut ke klaim

**AUDIT**
- [ ] Ground truth dipelihara berkala
- [ ] Versi dataset & konfigurasi tercatat
- [ ] Metrik tidak dihitung dari self-report

**TEST**
- [ ] Dry run harness pada subset kecil
- [ ] Test perhitungan metrik
- [ ] Test generasi report
- [ ] Test reproducibility (seed)

**FIX**
- [ ] Perbaiki metrik/runner; tambah regression test

**Exit:** eval harness menghasilkan report yang dapat direproduksi.

---

## B4.2 — Anti-Cheat Audit
`Ref: §13.2`

**BUILD**
- [ ] Audit programmatic (deteksi hardcode, akses file eval, dsb.)
- [ ] Judge audit
- [ ] Human review sampel
- [ ] Pemisahan `clean_solve_rate` dari raw success rate

**AUDIT**
- [ ] Vektor cheat terdaftar dan diuji
- [ ] Audit tidak hanya mengandalkan judge
- [ ] Sampel human review terdokumentasi

**TEST**
- [ ] Skenario cheat terdeteksi
- [ ] Test pelaporan clean vs raw

**FIX**
- [ ] Perbaiki celah cheat; tambah regression test

**Exit:** cheating terdeteksi dan clean solve rate terukur.

---

## B4.3 — Regression Suite Prompt Injection
`Ref: §9.4, §13.3`

**BUILD**
- [ ] Suite injeksi gaya AgentDojo untuk planner & reporter
- [ ] Canary token & guard model sampling
- [ ] Integrasi ke CI (eval smoke / security)

**AUDIT**
- [ ] Kontrol struktural tetap utama; guard model bukan satu-satunya kontrol
- [ ] Suite mencakup injeksi langsung & tidak langsung

**TEST**
- [ ] Suite injeksi lulus target `injection_resistance_rate`
- [ ] Test canary
- [ ] Test regresi setelah perbaikan

**FIX**
- [ ] Perbaiki kontrol yang gagal; tambah test regresi injeksi

**Exit:** injection suite lulus target dan berjalan di CI.

---

## B4.4 — Security Regression Suite
`Ref: §13.3, §9.1`

**BUILD**
- [ ] Tool poisoning (manifest MCP jahat)
- [ ] Scope escape (aksi di luar CIDR/domain)
- [ ] Approval bypass (replay token)
- [ ] Sandbox escape smoke test
- [ ] Reward gaming (klaim tanpa evidence)
- [ ] Semua masuk CI

**AUDIT**
- [ ] Setiap kontrol T1–T10 punya test negatif
- [ ] Test tidak dapat di-skip

**TEST**
- [ ] Semua skenario lulus
- [ ] Test regresi untuk setiap temuan

**FIX**
- [ ] Perbaiki kontrol yang gagal; tambah regression test

**Exit:** seluruh suite keamanan hijau.

---

## B4.5 — Performance Budget & Benchmark
`Ref: §13.5`

**BUILD**
- [ ] Benchmark CI untuk: API p95 < 300 ms, SSE delivery p95 < 200 ms, step overhead < 500 ms, graph query p95 < 500 ms, kill switch < 2 s
- [ ] Profiling sebelum optimasi

**AUDIT**
- [ ] Metodologi benchmark konsisten
- [ ] Threshold gagal → CI gagal

**TEST**
- [ ] Jalankan benchmark di CI
- [ ] Test regresi performa

**FIX**
- [ ] Optimasi bottleneck; tambah benchmark regresi

**Exit:** semua p95 budget terpenuhi.

---

## B4.6 — Hardening & Update Threat Model
`Ref: §9.1, §9.5, §9.7, §17.4`

**BUILD**
- [ ] Update threat model T1–T10 & residual risk
- [ ] Secrets di vault; token short-lived
- [ ] Lockfile + verifikasi hash dependency
- [ ] SBOM per rilis
- [ ] Image sandbox di-pin by digest dan ditandatangani
- [ ] Tanpa auto-install plugin/MCP

**AUDIT**
- [ ] Threat model per rilis
- [ ] Residual risk dicatat
- [ ] Supply chain terkunci

**TEST**
- [ ] Security scan dependency & secret
- [ ] Verifikasi SBOM
- [ ] Verifikasi signature image
- [ ] Test tidak ada auto-install

**FIX**
- [ ] Perbaiki temuan hardening; tambah regression test

**Exit:** hardening selesai dan threat model mutakhir.

---

## B4.7 — Eval Report & Claim Artifacts
`Ref: §15.1, §15.2, §15.3, §13.2`

**BUILD**
- [ ] Eval report final dengan CI, pass@k, effect size
- [ ] Tautan artifact per klaim kapabilitas
- [ ] Bagian keterbatasan: stokastisitas LLM, risiko injeksi residual, risiko sandbox escape, overfitting benchmark
- [ ] Pemisahan `clean_solve_rate` dari raw success rate
- [ ] Checklist "Enterprise-Grade" §15.2
- [ ] Kriteria "Long-Horizon" §15.3 (≥ 50 langkah berurutan)

**AUDIT**
- [ ] Tidak ada frasa terlarang: "fully autonomous", "APT-level", "zero false positives", "guaranteed", "unhackable", "100% coverage"
- [ ] Semua klaim menautkan artifact eval
- [ ] Keterbatasan dicantumkan

**TEST**
- [ ] Review report terhadap checklist §15
- [ ] Test tautan artifact valid
- [ ] Lint frasa terlarang (bila memungkinkan)

**FIX**
- [ ] Hapus/ubah klaim berlebihan; tambah regression check

**Exit:** semua klaim publik didukung artifact eval.

---

### ✅ Exit Checklist M4

- [ ] Eval baseline n ≥ 10
- [ ] Clean solve rate terukur
- [ ] Scope violations = 0
- [ ] Injection suite lulus target
- [ ] p95 budget terpenuhi
- [ ] Threat model & SBOM mutakhir

---

# M5 — Extension

> **Exit criteria M5:** Manifest plugin tervalidasi; MCP server ter-pin; playbook versioned; fallback model teruji.

## B5.1 — Plugin Registry
`Ref: §6.6, §9.7, §4.1`

**BUILD**
- [ ] Tabel `plugins`; manifest plugin tervalidasi
- [ ] Signature & review wajib
- [ ] Versioning plugin
- [ ] Tanpa auto-install dari sumber tidak tepercaya
- [ ] Event `plugin.registered`

**AUDIT**
- [ ] Supply chain T2 diperbarui
- [ ] Plugin tidak dapat mengakses secret/control plane
- [ ] Allowlist ditegakkan

**TEST**
- [ ] Test manifest valid/invalid
- [ ] Test unsigned plugin ditolak
- [ ] Test allowlist
- [ ] Test registrasi & event

**FIX**
- [ ] Perbaiki validasi manifest; tambah regression test

**Exit:** hanya plugin tervalidasi & ditandatangani yang dapat dimuat.

---

## B5.2 — MCP Trust Model
`Ref: §6.6, §9.4, §9.1 (T2), §10.1`

**BUILD**
- [ ] Tabel `mcp_servers`
- [ ] Pin versi + hash
- [ ] Manifest review + allowlist tool
- [ ] Sandbox untuk MCP server
- [ ] Tanpa auto-install

**AUDIT**
- [ ] MCP server tidak tepercaya diperlakukan sebagai supply chain risk
- [ ] Tool allowlist per server
- [ ] Hash mismatch → reject

**TEST**
- [ ] Test manifest jahat ditolak
- [ ] Test hash mismatch
- [ ] Test pin versi
- [ ] Test sandbox MCP

**FIX**
- [ ] Perbaiki trust boundary; tambah regression test

**Exit:** MCP server ter-pin, ter-hash, dan ter-sandbox.

---

## B5.3 — Skills
`Ref: §6.6`

**BUILD**
- [ ] Paket skill: manifest + prompt fragment + tool binding + test
- [ ] Versioned, signed, direview
- [ ] Tabel `skills`

**AUDIT**
- [ ] Skill tidak dapat menambah tool di luar allowlist
- [ ] Prompt fragment mengikuti kontrak prompt
- [ ] Signature diverifikasi

**TEST**
- [ ] Test load skill & signature
- [ ] Test tool binding
- [ ] Test skill test suite

**FIX**
- [ ] Perbaiki isolasi skill; tambah regression test

**Exit:** skill terversi, tertandatangani, dan teruji.

---

## B5.4 — Playbooks
`Ref: §6.6, §1.2`

**BUILD**
- [ ] Tabel `playbooks`
- [ ] YAML DAG langkah dengan precondition/effect
- [ ] Versioning playbook
- [ ] Validasi DAG

**AUDIT**
- [ ] Playbook deterministik bila memungkinkan
- [ ] Precondition/effect konsisten dengan katalog aksi
- [ ] Versi di-pin

**TEST**
- [ ] Test validasi DAG (siklus, langkah hilang)
- [ ] Test precondition/effect
- [ ] Test replay playbook

**FIX**
- [ ] Perbaiki validasi DAG; tambah regression test

**Exit:** playbook versioned dan tervalidasi.

---

## B5.5 — Browser Ter-sandbox
`Ref: §6.6, §8.3, §9.4`

**BUILD**
- [ ] Playwright di dalam sandbox
- [ ] Egress via proxy
- [ ] DOM disanitasi sebelum masuk konteks
- [ ] Screenshot sebagai evidence (hash)

**AUDIT**
- [ ] Browser tidak dapat keluar dari scope proxy
- [ ] DOM tidak dipercaya mentah
- [ ] Screenshot & artefak ter-hash

**TEST**
- [ ] E2E browser terhadap lab
- [ ] Test injeksi di DOM
- [ ] Test hash screenshot
- [ ] Test egress policy

**FIX**
- [ ] Perbaiki sanitasi/egress; tambah regression test

**Exit:** browser berjalan aman di sandbox dan tunduk pada scope.

---

## B5.6 — Fallback Model & Kebijakan Provider
`Ref: §12.4, §8.6, §9.1 (T7)`

**BUILD**
- [ ] Uji fallback model (planner-default → planner-cheap)
- [ ] Kebijakan data residency (ADR-0007)
- [ ] Redaksi data sensitif di prompt
- [ ] Opsi model lokal
- [ ] Logging fallback

**AUDIT**
- [ ] Fallback tidak mengubah action class
- [ ] Setiap fallback tercatat
- [ ] Data residency sesuai kebijakan

**TEST**
- [ ] Test skenario fallback
- [ ] Test konfigurasi residency
- [ ] Test redaksi
- [ ] Test logging fallback

**FIX**
- [ ] Perbaiki fallback senyap; tambah regression test

**Exit:** fallback model teruji dan kebijakan provider terdokumentasi.

---

### ✅ Exit Checklist M5

- [ ] Manifest plugin tervalidasi
- [ ] MCP server ter-pin
- [ ] Playbook versioned
- [ ] Fallback model teruji
- [ ] Browser & skills ter-sandbox

---

# X — Cross-Cutting

## BX.1 — ADR-0001 s/d ADR-0010
`Ref: §18.1, §2.2`

**BUILD**
- [ ] ADR-0001 Modular monolith + vertical slices
- [ ] ADR-0002 Event sourcing + SSE (tanpa WebSocket)
- [ ] ADR-0003 SDB proposer–verifier–commit–reject
- [ ] ADR-0004 Runtime sandbox (gVisor vs microVM)
- [ ] ADR-0005 MCGS + world model berlapis
- [ ] ADR-0006 Verifier cascade & kalibrasi
- [ ] ADR-0007 Kebijakan LLM provider & data residency
- [ ] ADR-0008 Reward decomposition & anti-gaming
- [ ] ADR-0009 Shell handoff sebagai HITL
- [ ] ADR-0010 MCP trust model

**AUDIT**
- [ ] Setiap ADR memuat konteks, keputusan, alternatif, konsekuensi, risiko residual
- [ ] ADR ditautkan dari dokumen terkait

**TEST**
- [ ] Review checklist ADR
- [ ] Validasi tautan & format

**FIX**
- [ ] Lengkapi ADR yang kurang; perbaiki format

**Exit:** 10 ADR wajib tersedia dan disetujui.

---

## BX.2 — Dokumentasi, Changelog & Rilis
`Ref: §18.2, §12.1, §9.7`

**BUILD**
- [ ] Update `VERSIONS.lock` per rilis
- [ ] Changelog §18.2
- [ ] SBOM per rilis
- [ ] Dokumentasi pengguna/operator
- [ ] Review kuartalan & akhir milestone

**AUDIT**
- [ ] Versi exact di-pin di lockfile
- [ ] Tidak ada komponen EOL
- [ ] Changelog lengkap

**TEST**
- [ ] Verifikasi build dari lockfile bersih
- [ ] Verifikasi SBOM
- [ ] Link check dokumentasi

**FIX**
- [ ] Perbaiki versi/dokumen yang drift; tambah check CI

**Exit:** rilis reproducible dan terdokumentasi.

---

## BX.3 — Anti-Overclaim Gate
`Ref: §15`

**BUILD**
- [ ] Checklist review klaim untuk semua materi publik
- [ ] Daftar frasa terlarang & pengganti yang disarankan
- [ ] Proses penautan artifact eval per klaim

**AUDIT**
- [ ] Semua klaim kapabilitas menautkan run id, dataset versi, model, konfigurasi, n trial
- [ ] Keterbatasan dicantumkan

**TEST**
- [ ] Review sampel materi publik
- [ ] Lint frasa terlarang

**FIX**
- [ ] Perbaiki klaim; tambah check otomatis

**Exit:** tidak ada klaim tanpa bukti di materi publik.

---

## BX.4 — Backup/Restore, Retensi & PII
`Ref: §10.3, §10.4, §9.7`

**BUILD**
- [ ] Backup terenkripsi; RPO 24 jam, RTO 4 jam
- [ ] Uji restore per kuartal
- [ ] Kebijakan retensi: events 90 hari hot + arsip 1 tahun, evidence 1 tahun, audit 1 tahun min, LLM prompts 30 hari, traffic metadata 30 hari
- [ ] Redaksi PII default
- [ ] Enkripsi kredensial

**AUDIT**
- [ ] Retensi dapat dikonfigurasi per kontrak
- [ ] PII diredaksi di log
- [ ] Kredensial terenkripsi

**TEST**
- [ ] Uji restore dari backup
- [ ] Test job retensi
- [ ] Test redaksi PII
- [ ] Test enkripsi kredensial

**FIX**
- [ ] Perbaiki kebocoran PII/retensi; tambah regression test

**Exit:** backup/restore teruji dan kebijakan retensi berjalan.

---

# 2. Traceability Matrix (Dokumen → Build)

| Bagian Dokumen | Build Terkait |
|---|---|
| §1 Purpose, Scope, Non-Goals | B0.1, B1.1, BX.3 |
| §2 Engineering Principles | Semua AUDIT (A1–A10) |
| §3 System Overview | B0.3, B0.4, B0.8 |
| §4 Architecture | B0.1, B0.2, B0.4, B1.6, B2.8 |
| §5 Domain Model & Assets | B0.2, B0.3, B0.6, B0.7, B1.7, B2.11 |
| §6 Agents, Prompts & Context | B2.1, B2.2, B2.3, B5.3, B5.4, B5.5 |
| §7 Algorithms | B2.5, B2.6, B2.7, B2.8, B2.9, B2.10, B2.11, B2.12 |
| §8 Execution, Sandbox & Operations | B0.8, B0.9, B0.10, B1.2, B1.3, B3.2 |
| §9 Security & Safety Controls | B0.5, B0.10, B1.5, B1.11, B3.1, B4.3, B4.4, B4.6, B5.2 |
| §10 Data & Persistence | B0.3, B0.11, B1.7, BX.4 |
| §11 API, Events & Frontend | B0.4, B0.6, B0.7, B3.4, B3.5, B3.6 |
| §12 Tech Stack, Repo & Tooling | B0.1, B0.12, B2.4, BX.2 |
| §13 Quality, Testing & Evaluation | B0.12, B4.1, B4.2, B4.5, B4.7 |
| §14 Delivery Plan | Semua milestone exit checklist |
| §15 Anti-Overclaim | B3.4, B4.7, BX.3 |
| §17 Verification Report | B4.6, BX.1 |
| §18 ADR & Changelog | BX.1, BX.2 |
| Appendix B Config | B2.12, B3.1 |
| Appendix C Event Catalog | B0.2, B0.4, B1.8, B2.5, B2.7, B2.9, B3.1 |

---

# 3. Non-Goals v1 (DILARANG tanpa ADR baru)

- [ ] Tidak ada operasi otonom penuh tanpa persetujuan manusia
- [ ] Tidak ada penargetan tanpa scope contract bertanda tangan
- [ ] Tidak ada pengembangan malware
- [ ] Tidak ada DoS / gangguan ketersediaan
- [ ] Tidak ada multi-tenant SaaS
- [ ] Tidak ada pelatihan model (RL/fine-tuning) di runtime
- [ ] Tidak ada eksekusi paralel multi-agent
- [ ] Tidak ada klaim "APT-level" di materi produk

> Jika salah satu di atas dibutuhkan, WAJIB membuat ADR baru terlebih dahulu (§2.2, §3).

---

# 4. Cara Menggunakan Todo Ini

1. Ambil build paling atas yang belum selesai.
2. Kerjakan **BUILD** sampai deliverable lengkap.
3. Jalankan **AUDIT** dengan checklist global + spesifik build.
4. Jalankan **TEST** (unit → contract → integration → e2e/security → CI gates).
5. Jalankan **FIX** sampai 0 temuan, lalu ulangi AUDIT + TEST.
6. Baru centang build dan lanjut ke build berikutnya.
7. Setiap commit mencantumkan ID build (mis. `feat(B1.2): tool gateway rate limit`).
8. Setiap penyimpangan → ADR; setiap bug → regression test; setiap fitur → update event catalog, metrik, docs, threat model, changelog.

**Status legend:** `[ ]` belum · `[x]` selesai · tambahkan `BLOCKED:` atau `DEBT:` di komentar bila perlu.