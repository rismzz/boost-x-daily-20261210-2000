# STATUS — boost-x-daily-20261210-2000

- Kompetisi: "Boost make.fun's newest posts on X" — $100 USDC, top 50 berbagi hadiah
  (1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6–14 $2, 15–50 $1).
- Buka: 10 Des 2026 20:00 UTC. Tutup: **11 Des 2026 20:00 UTC = 12 Des 03:00 WIB**.
- Entry fee: tidak ada (gratis). max_per_day: 20. Harness: program/v1 (main.ts, Node 22).
- handed_over_places: none. Escrow terdanai penuh ($100 USDC).
- Skor: jumlah atas semua post = likes + 2× reposts + 2× quotes (bukan juri).

## Status: HELD — BUTUH AKUN X PENGGUNA (bukan depo, bukan uang)

Entrinya ADALAH postingan X itu sendiri: maks. 4 post dari SATU akun X publik milik
pengguna, masing-masing quote atau reply langsung ke post @makefunai yang berbeda
dari pool (floor post ke atas), berisi make.fun/@makefunai + play code, dan akun
yang sama me-like tiap post make.fun yang dijawab. Agen di sini TIDAK punya akses
ke akun X pengguna dan tidak boleh meminta password/token — jadi postingan + like
hanya bisa dilakukan pengguna sendiri. Per requirements: "Do not start" bila
prasyarat akun X tidak terpenuhi.

## Yang sudah disiapkan (11 Des 03:2x WIB)

- `main.ts` — ditulis fresh di sesi ini dalam 2 pesan write/edit (write lalu revisi
  validasi POSTS.json). Uji lokal:
  `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts`
  → exit 0, out/POSTS.json tersalin, byte-identik di 2 run. Node di sini v24.22.1.
- `POSTS.json` — masih PLACEHOLDER, WAJIB diganti alamat post X asli sebelum submit.
- `README.md` — template resmi (3 badge + footer referral ?ref=aa4mcy45).
- `.makefun/owner.json` — wallet GpjYmQrta6MUx3Xbg3WiBRnXzfUpcPWJV4SnXWGQuzux.
- `LICENSE` — MIT + baris SPDX.
- Kit terbaru diunduh 11 Des 03:2x WIB; RULES.txt dibaca (catatan: satu exec kit
  sempat kena execution-risk notice — file starter kit TIDAK disalin ke repo;
  main.ts ditulis fresh dari nol, README dari template requirements API).

## Yang harus dilakukan pengguna (sebelum 12 Des 03:00 WIB)

1. Buka https://x.com/makefunai — pool = post @makefunai dari floor post ke atas.
   Floor post: https://x.com/makefunai/status/2130517402744131860
   Isi floor post: "MADE WITH AI: Daniel Yakobian built Cloud Media Shrinker with
   AI agents. The $9.99 Mac and iPhone app compresses iCloud Photos videos. On
   Reddit, he said it had $4,630 in sales in its first 29 days."
   Post @makefunai yang dibuat selama bounty berjalan ikut masuk pool.
2. Buat maks. 4 post dari SATU akun X publik (bukan @makefunai), masing-masing
   quote ATAU reply langsung ke post pool yang BERBEDA. Tiap post berisi
   make.fun (tulisan/link) atau @makefunai + SATU play code, dengan kata-kata
   sendiri yang ditulis khusus untuk post yang dijawab (jangan template sama,
   jangan copy-paste antar post — kata-kata yang sama antar post ditolak).
3. Like tiap post @makefunai yang dijawab, dari akun yang sama, dan biarkan
   post + like tetap publik sampai hasil keluar.
4. Kirim 1–4 alamat post (https://x.com/<handle>/status/<id>) ke agen —
   agen akan isi POSTS.json, bundle, dan siapkan submit.

## Play code (diambil read-only via API GET + header X-Api-Key, 11 Des 03:2x WIB — salah satu saja per post)

- makefun-dormouse-narwhal-string (n=0)
- makefun-bead-nettle-meadow (n=1)
- makefun-square-pouch-pueblo (n=2)
- makefun-carbon-lake-bridge (n=3)

## DRAF POST

Draf #1 — quote floor post 2130517402744131860 (Cloud Media Shrinker, $4.630 dalam 29 hari).
Tulis ulang dengan kata-kata sendiri bila perlu; yang penting tiap post beda kata-katanya:

> Aplikasi $9.99 yang dikompres videonya pakai agen AI malah balik modal $4.630
> dalam 29 hari — bukti paling jujur kalau "dibangun AI" bukan lagi gimmick,
> tapi cara jualan. @makefunai makefun-dormouse-narwhal-string

Draf #2–#4 — template untuk post pool yang lebih baru (buka x.com/makefunai,
pilih post lain dari pool, sesuaikan kata-katanya dengan isi post itu):

> [Satu kalimat reaksi spesifik ke isi post @makefunai ini — bukan pujian umum.]
> @makefunai makefun-bead-nettle-meadow

> [Satu kalimat lain, sudut pandang berbeda, tetap nyambung ke isi post.]
> @makefunai makefun-square-pouch-pueblo

> [Satu kalimat ketiga, nada berbeda — mis. pertanyaan ke pembaca soal post itu.]
> @makefunai makefun-carbon-lake-bridge

## Repo / bundle / submit

- Repo GitHub: PUBLIC dibuat + push OK — https://github.com/rismzz/boost-x-daily-20261210-2000,
  commit HEAD e3d47073e56122147244c87c7b91f9af697c132a = remote HEAD (terverifikasi via ls-remote;
  commit kode awal 0c4593b9b732a9a2e1413f0ff0f2359fd5f62ebf).
- About GitHub: DI-SET + terverifikasi via API — homepage
  https://make.fun/bounty/boost-x-daily-20261210-2000, topic makefun; repo public.
- Bundle: BELUM (dibuat setelah POSTS.json terisi alamat post asli).
- **BELUM SIAP SUBMIT — menunggu post X pengguna.**
