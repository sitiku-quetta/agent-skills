# Inventaris Skill dari Link & Bookmark Quetta

Dibuat 20 Des 2026 setelah teguran Quetta: link belajar yang diberikan banyak, yang jadi skill cuma 5. File ini ledger statusnya. Aturan: tiap item berakhir sebagai **jadi skill**, **pelajaran ditanam**, **antre audit**, atau **ditolak/usang**. Kode asing tidak diinstall sebelum audit penuh (skill `audit_skill_asing`); pelajarannya diserap tanpa menunggu audit.

## Ringkasan jujur

- Skill kita sekarang **9** (5 lama + 4 baru hasil penyerapan 20 Des 2026): animasi_web_keren, animate_ui, api_ai_gratis, belajar_dari_sumber, riset_crypto_mendalam, strategi_trading_memecoin, audit_skill_asing, produksi_video_ai, validasi_bisnis_konten.
- Item skill/repo/alat dari daftar bernama: **59** (SZA 4 + Chrestella 15 + Isk 15 + Isk 6 pustaka UI + Yuanye 12 + Hadi 6 + huashu-motion 1). Dari 59 itu, yang benar-benar terinstall sebagai skill cuma **1** (Animate UI). Pelajaran kelompoknya ditanam ke skill animasi, tapi **nama persis 15 repo Chrestella, 15 repo Isk, 12 tools Yuanye, dan 5 dari 6 plugin Hadi belum tercatat lengkap** di catatan kita — itu belum dibedah satu per satu, jangan diklaim sudah.
- Provider API: tokengratis 28 provider diverifikasi (21 baru, 4 lolos masuk router); repo awesome-free-ai-apis jadi sumber awal 8 provider pertama. Total provider terverifikasi di router: 12.
- Bookmark X: ±387 terbaca dari total yang tidak terhitung pasti, ada segmen terlewat (~17 Sep–15 Agu 2025 dll). Pelajaran temanya ditanam, tapi tidak semua item individual jadi skill dan memang tidak semuanya layak.

## A. Daftar skill/repo dari bookmark & link

| Sumber | Item | Status |
|---|---|---|
| SZA @Szaonly666 | reanimate (NiazMorshed2007, MIT), reav (kunchenguid, MIT), unslop (heydamir, CC BY 4.0), brag (latent-spaces, MIT) | Pelajaran ditanam ke `animasi_web_keren`; audit permukaan 20 Des 2026 di `~/workspace/proactivity/audit-sza-4/AUDIT-4-SKILL-SZA.md` — reav kandidat install pertama, reanimate/brag tahan, unslop audit belum tuntas; **belum ada yang diinstall**, audit skrip penuh + pin commit wajib sebelum install |
| Chrestella @moonestellee | 15 repo script-to-export (PLAN→GENERATE→ASSETS→EDIT→MEASURE) | Pelajaran pipeline ditanam ke `animasi_web_keren`; nama repo belum tercatat lengkap, **antre identifikasi + audit prioritas 2** |
| Isk @iskunzhenbai | 15 repo animasi UI | Pelajaran umum ditanam; nama belum tercatat lengkap, **antre identifikasi + audit prioritas 3** |
| Isk (markah 6 pustaka UI) | Animate UI | **Jadi skill** `animate_ui` (diaudit, terinstall) |
| Isk (markah 6 pustaka UI) | React Bits, Aceternity UI, Motion Primitives, Cult UI, libraries.dev (5) | Pelajaran ditanam (library per proyek, cek lisensi); **antre audit per proyek** bila mau dipakai; MCP React Bits/Cult UI 404 saat dicek |
| Yuanye @zhngly165618 | 12 tools studio video | Pelajaran pipeline studio ditanam ke `animasi_web_keren` + `riset_crypto_mendalam`; nama tools belum tercatat satu per satu, **antre identifikasi** bila mau dipakai |
| Hadi | 6 plugin (termasuk muse-xkit) | Pelajaran umum ditanam (audit dulu); 5 nama lain belum tercatat, **antre identifikasi + audit prioritas 2** |
| @yulan666 | huashu-motion | Pelajaran ditanam ke `animasi_web_keren` atas pilihan Quetta; kode tidak diaudit/diinstall, audit hanya bila mau dipasang |
| Ngelantur Indonesia | Video seniman vs desainer | Pelajaran ditanam ke `animasi_web_keren` |
| Klip Arcane dari Quetta | Referensi epic scene | Pelajaran ditanam ke `animasi_web_keren` + references/arcane-style.md |
| Riset Nolan/Zimmer | Cinematography, grading, soundtrack | Pelajaran ditanam ke `animasi_web_keren` + references/nolan-cinematography.md |
| Bichler & Nitzan | 11 situs arsip + Capital as Power | Pelajaran ditanam ke `riset_crypto_mendalam` (lensa kekuasaan) + memori topik |
| Bookmark 21 Des 2026 | ui-ux-pro-max-skill (nextlevelbuilder, MIT, commit `3e3f09b`) | Audit skrip penuh sub-skill inti **lolos terbatas** (stdlib lokal, tanpa jaringan/key); CLI + skill turunan ber-API key tidak ikut; **terinstall terpin** 21 Des 2026 atas izin Quetta ("Asal aman gpp") ke `~/workspace/custom-skills/ui_ux_pro_max/` (90 file subset + skill.yaml/NOTICE/LICENSE lokal). Laporan: `~/workspace/proactivity/audit-bookmark-21des/AUDIT-3-KANDIDAT.md` |
| Bookmark 21 Des 2026 | nuwa-skill (alchaincyf/Huashu, MIT, commit `5512559`) | Audit **lolos** (SKILL+references+4 skrip lokal; yt-dlp subtitle hanya URL pengguna); examples tokoh nyata tidak ikut; **terinstall terpin** 21 Des 2026 atas izin Quetta ke `~/workspace/custom-skills/nuwa/` (13 file subset + skill.yaml/NOTICE/LICENSE lokal); pelajaran distilasi ditanam ke `belajar_dari_sumber` |
| Bookmark 21 Des 2026 | cinetic (Leonxlnx, MIT, commit `3f7836b`) | **Ditahan**: kit Remotion 290 skrip ±49.865 baris, ambil aset banyak host, API key env opsional, lisensi Remotion terpisah, dependensi npm belum diaudit; pelajaran ditanam ke `animasi_web_keren` |
| Bookmark 21 Des 2026 | Parallel MCP, Scrapling, Concat, Grok X Search | **Ditahan**: hosted pihak ketiga / scraping stealth / binary AGPL / butuh langganan-key xAI |
| Bookmark 21 Des 2026 | muse-deck, muse-discord-chat | **Jangan install**: risiko sesi login/token/ToS |
| Bookmark 21 Des 2026 | Insight konten AI satyaxbt, humor desain minimalis | Pelajaran dicatat sebatas yang terbaca di `validasi_bisnis_konten` + `animasi_web_keren`; detail isi postingan belum tercatat, tidak dikarang |

## B. API & provider gratis

| Sumber | Item | Status |
|---|---|---|
| @lwssfxhj → RitOnchain/awesome-free-ai-apis | Repo agregator (klaim 89 provider) | Diverifikasi ke sumber resmi; 8 provider pertama masuk router; jadi skill `api_ai_gratis` |
| tokengratis.id | 28 provider (7 sudah ada, 21 baru) | 21 diverifikasi satu per satu; NVIDIA NIM, Vaaya, Cohere, CLōD lolos masuk router; sisanya gugur/ditahan dengan alasan di LAPORAN.md; pelajaran verifikasi ditanam ke `api_ai_gratis` |
| Bookmark trik API/token gratis lain | Eric Tencent free tokens, dll | Belum dibedah individual; aturan saringan `api_ai_gratis` berlaku, jangan percaya klaimnya |

## C. Tema bookmark yang pelajarannya sekarang jadi skill (20 Des 2026)

| Tema | Sumber | Status |
|---|---|---|
| Trading/memecoin: retest entry, filter tren, sizing likuiditas, ladder TP, cut loss | jad, Didi, Minervini, Kiriko, Miyu, $QF/$FLOP, deposito 6,5%, Rolex Indicator | **Jadi skill baru** `strategi_trading_memecoin` (sebelumnya cuma catatan + jurnal) |
| Audit repo/plugin asing | Aturan Quetta + pengalaman Animate UI, Antigravity, HappyWan | **Jadi skill baru** `audit_skill_asing` |
| Produksi video AI & pilihan generator | Duel pedang v1–v3, Flow/Veo, Kling/Dreamina/PixVerse/Hailuo, Wan/ComfyUI/FramePack, HappyWan | **Jadi skill baru** `produksi_video_ai` |
| Bisnis/konten: validasi kas, yield bersih | Alpukat, pendapatan kedua, kos, bookmark konten/affiliate | **Jadi skill baru** `validasi_bisnis_konten` |
| Narasi bullrun & kematangan tema | Diskusi Quetta + radar + bookmark x402/prediction/L1/Aster/Hyperliquid | Pelajaran ditanam ke `riset_crypto_mendalam` (bagian narasi) 20 Des 2026 |
| Belajar dari koleksi sumber | Koreksi Quetta soal scroll vs belajar | **Jadi skill** `belajar_dari_sumber`, ditambah aturan status tiap link 20 Des 2026 |

## D. Alat yang dipakai/dites, bukan skill

| Alat | Status |
|---|---|
| Google Flow (Veo 3.1 Lite) | Dipakai, jalur video terpilih; aturannya di `produksi_video_ai` |
| Antigravity CLI 1.6.1 | Terinstall (installer diaudit); sesi login belum terkunci karena timeout server Google |
| HappyWan / happymotion.app | Dites, gagal, Quetta bilang skip; wrapper belum terverifikasi |
| Muse Video 2 | Ditolak karena negara/wilayah akun; jangan retry |
| Wan 2.2/ComfyUI, FramePack, HunyuanVideo lokal | Diriset, diparkir atas pilihan Quetta (fokus Flow) |
| Cline, Grok, FounderPal, DamiDefi, dll (bookmark atas) | Terbaca sebagai tema AI/konten; belum dibedah jadi skill individual |

## E. Ditolak / usang / belum disentuh

- Grid trading FTX (bookmark tertua 2021): usang dan berisiko, tidak dipakai.
- Trik VPN/geoblock Pump.fun dan video meme 200x: klaim tidak terverifikasi, ditolak sebagai aturan.
- Alat anti-detect browser (bookmark Zichao): tidak diserap; berisiko melanggar aturan platform.
- Segmen bookmark yang terlewat (~17 Sep–15 Agu 2025 dan lompatan lain): belum tersisir; Quetta bilang sebagian besar terbaca itu cukup, jadi tidak disisir ulang tanpa perintah baru.
- Markah terbaru setelah SZA/Isk yang sempat diminta dicek lalu distop Quetta: belum dibaca.

## Antrean audit (urutan prioritas)

1. **reav** — audit skrip penuh selesai 21 Des 2026 di `~/workspace/proactivity/audit-reav-final/AUDIT-REAV-FINAL.md`: layak install mode lokal pada commit terpin `47d1145`, tanpa lavish-axi/studio, tanpa hosted listening, tanpa unduh model tanpa persetujuan; tersisa izin Quetta untuk install uv resmi + uji sandbox klip sendiri. reanimate/brag ditahan (relevansi rendah/dependensi belum diaudit), unslop audit belum tuntas.
2. **Plugin Hadi (6, termasuk muse-xkit)** dan **15 repo Chrestella** — identifikasi nama persisnya dulu dari postingan asal, baru audit yang paling relevan.
3. **15 repo animasi UI Isk** dan **5 pustaka UI** — audit hanya saat proyeknya benar-benar butuh, sebagai dependensi per proyek.
4. **12 tools Yuanye** dan **huashu-motion** — hanya bila mau dipasang; pelajarannya sudah ditanam.

## Cara memperbarui file ini

Tiap link/bookmark baru masuk, tambahkan barisnya di sini dengan status awal, lalu ubah statusnya saat pelajarannya ditanam, audit selesai, atau ditolak. Angka ringkasan di atas ikut diperbarui, jujur apa adanya.
