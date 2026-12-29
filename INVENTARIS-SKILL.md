# Inventaris Skill dari Link & Bookmark Quetta

Dibuat 20 Des 2026 setelah teguran Quetta: link belajar yang diberikan banyak, yang jadi skill cuma 5. File ini ledger statusnya. Aturan: tiap item berakhir sebagai **jadi skill**, **pelajaran ditanam**, **antre audit**, atau **ditolak/usang**. Kode asing tidak diinstall sebelum audit penuh (skill `audit_skill_asing`); pelajarannya diserap tanpa menunggu audit.

## Ringkasan jujur

- Skill di salinan repo sekarang **13**: animasi, animate_ui, api_ai_gratis, audit_skill_asing, belajar_aktif, belajar_dari_sumber, bereskan_sesi_login, nuwa, riset_crypto_mendalam, strategi_trading_memecoin, tulis_tanpa_rasa_ai, ui_ux_pro_max, validasi_bisnis_konten. Pada 27 Des 2026 `animasi_web_keren` diganti nama jadi `animasi` dan `produksi_video_ai` digabung ke dalamnya, lalu pelajaran Video Prompt dan Remotion ditanam ke `animasi`, dan dua skill baru `belajar_aktif` serta `tulis_tanpa_rasa_ai` ditambahkan dari twit AylaHusnah 27 Des 2026. Repo GitHub sitiku-quetta/agent-skills sebelumnya terverifikasi menampilkan 12 folder pada 21 Des 2026, salinan lokal repo sudah disiapkan dengan struktur 13 skill untuk diunggah.
- Item skill/repo/alat dari daftar bernama: **59** (SZA 4 + Chrestella 15 + Isk 15 + Isk 6 pustaka UI + Yuanye 12 + Hadi 6 + huashu-motion 1). Dari 59 itu, yang terinstall sebagai skill baru **1** (Animate UI); UI/UX Pro Max dan Nuwa yang terinstall 21 Des 2026 berasal dari bookmark baru di luar hitungan 59 ini. Pelajaran kelompoknya ditanam ke skill animasi, tapi **nama persis 15 repo Chrestella, 15 repo Isk, dan 12 tools Yuanye belum tercatat lengkap** — itu belum dibedah satu per satu, jangan diklaim sudah. Enam plugin Hadi teridentifikasi dan diaudit 22 Des 2026: 3 layak install terpin (muse-xkit, muse-skill-manager, muse-video-prompt-skill dimodifikasi lokal), Agent Reach ditahan, muse-active-learning pelajaran saja, awesome-muse-skills ditolak wholesale. Dari 15 repo Chrestella baru 4 nama terverifikasi (muse-video-prompt-skill, muse-video-skill, awesome-muse-skills, chatterbox); 11 sisanya belum teridentifikasi karena mirror postingan terpotong di item 4.
- Provider API: tokengratis 28 provider diverifikasi (21 baru, 4 lolos masuk router); repo awesome-free-ai-apis jadi sumber awal 8 provider pertama. Total provider terverifikasi di router: 12.
- Bookmark X: ±387 terbaca dari total yang tidak terhitung pasti, ada segmen terlewat (~17 Sep–15 Agu 2025 dll). Pelajaran temanya ditanam, tapi tidak semua item individual jadi skill dan memang tidak semuanya layak.

## A. Daftar skill/repo dari bookmark & link

| Sumber | Item | Status |
|---|---|---|
| SZA @Szaonly666 | reanimate (NiazMorshed2007, MIT), reav (kunchenguid, MIT), unslop (heydamir, CC BY 4.0), brag (latent-spaces, MIT) | Pelajaran ditanam ke `animasi`; audit permukaan 20 Des 2026 di `~/workspace/proactivity/audit-sza-4/AUDIT-4-SKILL-SZA.md` — reav layak install lokal (menunggu izin uv), reanimate/brag tahan, unslop audit tuntas 21 Des 2026 commit `7b01aa9` — skrip bersih tapi cukup pelajarannya karena tumpang tindih UI/UX Pro Max; **belum ada yang diinstall dari kelompok ini** |
| Chrestella @moonestellee | 15 repo video (tahap terbaca: PLAN THE VIDEO, VOICE AND SOUND) | Identifikasi 22 Des 2026 ketemu **4/15**: muse-video-prompt-skill, muse-video-skill, awesome-muse-skills, chatterbox (retired Agu 2026); 11 nama belum teridentifikasi, mirror terpotong di item 4 — laporan `~/workspace/proactivity/identifikasi-chrestella/IDENTIFIKASI-15-REPO-CHRESTELLA.md`. Ringkasan pipeline lama PLAN→GENERATE→ASSETS→EDIT→MEASURE dinyatakan parafrase tak terverifikasi, jangan dipakai buat audit |
| Isk @iskunzhenbai | 15 repo animasi UI | Pelajaran umum ditanam; nama belum tercatat lengkap, **antre identifikasi + audit prioritas 3** |
| Isk (markah 6 pustaka UI) | Animate UI | **Jadi skill** `animate_ui` (diaudit, terinstall) |
| Isk (markah 6 pustaka UI) | React Bits, Aceternity UI, Motion Primitives, Cult UI, libraries.dev (5) | Pelajaran ditanam (library per proyek, cek lisensi); **antre audit per proyek** bila mau dipakai; MCP React Bits/Cult UI 404 saat dicek |
| Yuanye @zhngly165618 | 12 tools studio video | Pelajaran pipeline studio ditanam ke `animasi` + `riset_crypto_mendalam`; nama tools belum tercatat satu per satu, **antre identifikasi** bila mau dipakai |
| Hadi @HadiATG666 | muse-xkit, Agent Reach, muse-skill-manager, muse-active-learning, muse-video-prompt-skill, awesome-muse-skills | Audit 22 Des 2026 di `~/workspace/proactivity/audit-hadi-6/AUDIT-6-PLUGIN-HADI.md`: muse-xkit (`72602c6d`), muse-skill-manager (`b77c30f6`), muse-video-prompt-skill (`e1845025`, buang default Mandarin penulis) **layak install terpin, menunggu izin Quetta**; Agent Reach ditahan (cookie sesi Chrome, installer pihak ketiga); muse-active-learning pelajaran saja (aturan global + memori tandingan); awesome-muse-skills tolak wholesale, katalog cari saja. Belum ada yang diinstall |
| @yulan666 | huashu-motion | Pelajaran ditanam ke `animasi` atas pilihan Quetta; kode tidak diaudit/diinstall, audit hanya bila mau dipasang |
| Ngelantur Indonesia | Video seniman vs desainer | Pelajaran ditanam ke `animasi` |
| Klip Arcane dari Quetta | Referensi epic scene | Pelajaran ditanam ke `animasi` + references/arcane-style.md |
| Riset Nolan/Zimmer | Cinematography, grading, soundtrack | Pelajaran ditanam ke `animasi` + references/nolan-cinematography.md |
| Bichler & Nitzan | 11 situs arsip + Capital as Power | Pelajaran ditanam ke `riset_crypto_mendalam` (lensa kekuasaan) + memori topik |
| Bookmark 21 Des 2026 | ui-ux-pro-max-skill (nextlevelbuilder, MIT, commit `3e3f09b`) | Audit skrip penuh sub-skill inti **lolos terbatas** (stdlib lokal, tanpa jaringan/key); CLI + skill turunan ber-API key tidak ikut; **terinstall terpin** 21 Des 2026 atas izin Quetta ("Asal aman gpp") ke `~/workspace/custom-skills/ui_ux_pro_max/` (90 file subset + skill.yaml/NOTICE/LICENSE lokal). Laporan: `~/workspace/proactivity/audit-bookmark-21des/AUDIT-3-KANDIDAT.md` |
| Bookmark 21 Des 2026 | nuwa-skill (alchaincyf/Huashu, MIT, commit `5512559`) | Audit **lolos** (SKILL+references+4 skrip lokal; yt-dlp subtitle hanya URL pengguna); examples tokoh nyata tidak ikut; **terinstall terpin** 21 Des 2026 atas izin Quetta ke `~/workspace/custom-skills/nuwa/` (13 file subset + skill.yaml/NOTICE/LICENSE lokal); pelajaran distilasi ditanam ke `belajar_dari_sumber` |
| Bookmark 21 Des 2026 | cinetic (Leonxlnx, MIT, commit `3f7836b`) | **Ditahan**: kit Remotion 290 skrip ±49.865 baris, ambil aset banyak host, API key env opsional, lisensi Remotion terpisah, dependensi npm belum diaudit; pelajaran ditanam ke `animasi` |
| Bookmark 21 Des 2026 | Parallel MCP, Scrapling, Concat, Grok X Search | **Ditahan**: hosted pihak ketiga / scraping stealth / binary AGPL / butuh langganan-key xAI |
| Bookmark 21 Des 2026 | muse-deck, muse-discord-chat | **Jangan install**: risiko sesi login/token/ToS |
| Bookmark 21 Des 2026 | Insight konten AI satyaxbt, humor desain minimalis | Pelajaran dicatat sebatas yang terbaca di `validasi_bisnis_konten` + `animasi`; detail isi postingan belum tercatat, tidak dikarang |

| Twit AylaHusnah 26 Des 2026 | skill-video-muse.md | **Audit isi selesai 27 Des 2026, pelajaran ditanam ke `animasi`, tidak diinstall sebagai skill terpisah.** File 148 baris yang diupload Quetta adalah panduan kemampuan dan menu prompt video edukasi vertikal berbasis kode, bukan kode eksekusi. Tidak ada permintaan API key, password, shell, unduhan, atau instruksi tersembunyi yang ditemukan. Nilai utamanya menu gaya, narasi satu take, item menetap tidak berkedip, visual baru tiap kalimat, verifikasi fakta dan frame. Tidak cocok sebagai pengganti bagian produksi video AI di `animasi` untuk generator realistis, duel pedang, atau hook dewasa. Alat yang disebut seperti Remotion tetap butuh audit lisensi dan dependensi sebelum dipasang. |

| Link Quetta 27 Des 2026 | anomalyco/blood | **Terinstall terisolasi untuk belajar atas perintah Quetta 27 Des 2026.** Bahasa systems pre-alpha dari Anomaly, compile native dan WebAssembly, ownership tanpa garbage collector dan tanpa lifetime parameter, fungsi menyatakan service yang dipakai agar test bisa mengganti service, structured concurrency, compile time code generation, library bawaan luas. Repo publik MIT, dibuat 12 Des 2026, 13.217 stars dan 3.917 commits saat dicek 27 Des 2026. Peringatan resmi repo: early pre-alpha, tidak ada backward compatibility sebelum 1.0, ownership checker punya known gaps, cryptography dan TLS unaudited, jangan production. Pelajaran desain yang dicatat: capability eksplisit per fungsi, test service replacement, incremental check, dan batteries included dalam satu repo. Installer diaudit sebelum dijalankan: HTTPS only, SHA-256 fail closed, cek traversal dan tipe entri arsip, tanpa sudo, smoke test binary. Blood 0.0.23 terinstall di `~/workspace/blood-learn/toolchain`, proyek hello dan modal lolos test, run, dan check. Binary compiler sendiri belum diaudit baris per baris, jadi tetap jangan production dan jangan beri kredensial. |

| Twit AylaHusnah 27 Des 2026 | muse-active-learning (shuo4476-ship-it, MIT) | **Audit selesai, jadi skill custom `belajar_aktif` versi Indonesia.** SKILL.md resmi dibaca penuh. Alurnya cek ingatan dulu, cari sumber resmi dengan rahasia dibuang, konfirmasi cara baru, catat hanya sesudah user puas, metode naik jadi skill sesudah 5 kali pakai dan 2 perbaikan terverifikasi. Promosi grup QQ dan penulisan AGENTS global dibuang. Template AGENTS-snippet yang disebut brief tidak ketemu di path raw itu, 404, jadi tidak dipakai. Kode asing tidak diinstall. |
| Twit AylaHusnah 27 Des 2026 | lieflat-less-ai-tone (larashero3-dotcom) | **Audit selesai, jadi skill custom `tulis_tanpa_rasa_ai` versi Indonesia.** SKILL.md resmi 510 baris dibaca penuh. Metode deteksi berlapis, laporan temuan sebelum menulis ulang, ubahan sekecil mungkin, informasi dan struktur dipertahankan, pola yang terbukti berbalik tidak diubah. Script Python tidak dijalankan dan tidak disalin karena spesifik Mandarin dan ada aspek lisensi komersial. Aturan Quetta soal strip panjang, caption, dan sosmed tetap menang. |
| Twit AylaHusnah 27 Des 2026 | muse-xkit (Jonnyhlkw) | **Ditahan, tidak diinstall dan tidak dijalankan.** SKILL.md resmi dibaca penuh. Isinya membaca X lewat scraping pihak ketiga, FxEmbed, Nitter, Tor, autostart SearXNG, dan API key opsional. Risiko mengakali batas X dan larangan Quetta memakai X, jadi tidak dipakai buat jalan pintas. Pelajaran yang dicatat hanya batasnya, data pihak ketiga diperlakukan tidak tepercaya dan saluran resmi tetap jalur utama. |
| Twit AylaHusnah 27 Des 2026 | find-skills (vercel-labs/skills) | **Pelajaran ditanam ke aturan audit, tidak diinstall.** SKILL.md resmi dibaca penuh. Nilai utamanya jangan merekomendasikan skill dari hasil pencarian saja, periksa jumlah install, reputasi sumber, stars, audit keamanan, dan isi repo, jangan install tanpa konfirmasi eksplisit dan jangan lewati prompt konfirmasi. Risiko supply chain `npx skills add` tetap berlaku, jadi pencarian skill berikutnya tetap lewat `audit_skill_asing` dan inventaris ini. |
| Twit AylaHusnah 27 Des 2026 | muse-video-prompt-skill (masonmosen) | **Audit selesai, pelajaran ditanam ke `animasi`.** SKILL.md resmi dibaca penuh. Prompt enam bagian, durasi ditulis eksplisit, video panjang dipecah per beat dengan kontinuitas segmen, frame tiap segmen diverifikasi, audio dan gerak bibir yang tidak terperiksa disebut apa adanya, kartu kasus tiap percobaan. Preferensi bahasa Mandarin dan dialog Taiwan dibuang, diganti bahasa Indonesia dan aturan Quetta. Kode asing tidak diinstall. |
| Twit AylaHusnah 27 Des 2026 | remotion-dev/skills | **Pelajaran ditanam ke `animasi`, Remotion tidak diinstall.** Struktur repo dan SKILL.md best practices, create, render, captions dibaca. Repo resmi Remotion, 10.347 stars saat dicek, skill versi 4.0.551. Pelajarannya buka pratinjau Studio sebelum membangun, render hanya atas permintaan eksplisit, sebutkan komposisi, caption sebagai data berwaktu, lisensi diperiksa sebelum komersial. Install Remotion atau menjalankan npx menunggu keputusan Quetta sesudah audit lisensi dan dependensi. |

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
| Produksi video AI & pilihan generator | Duel pedang v1–v3, Flow/Veo, Kling/Dreamina/PixVerse/Hailuo, Wan/ComfyUI/FramePack, HappyWan | **Jadi skill baru** `animasi` |
| Bisnis/konten: validasi kas, yield bersih | Alpukat, pendapatan kedua, kos, bookmark konten/affiliate | **Jadi skill baru** `validasi_bisnis_konten` |
| Narasi bullrun & kematangan tema | Diskusi Quetta + radar + bookmark x402/prediction/L1/Aster/Hyperliquid | Pelajaran ditanam ke `riset_crypto_mendalam` (bagian narasi) 20 Des 2026 |
| Belajar dari koleksi sumber | Koreksi Quetta soal scroll vs belajar | **Jadi skill** `belajar_dari_sumber`, ditambah aturan status tiap link 20 Des 2026 |

## D. Alat yang dipakai/dites, bukan skill

| Alat | Status |
|---|---|
| Google Flow (Veo 3.1 Lite) | Dipakai, jalur video terpilih; aturannya di `animasi` |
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

1. **reav** — audit skrip penuh selesai 21 Des 2026 di `~/workspace/proactivity/audit-reav-final/AUDIT-REAV-FINAL.md`: layak install mode lokal pada commit terpin `47d1145`, tanpa lavish-axi/studio, tanpa hosted listening, tanpa unduh model tanpa persetujuan; tersisa izin Quetta untuk install uv resmi + uji sandbox klip sendiri. reanimate/brag ditahan (relevansi rendah/dependensi belum diaudit), unslop audit tuntas 21 Des 2026 di `~/workspace/proactivity/audit-unslop-final/AUDIT-UNSLOP-FINAL.md` — cukup pelajarannya, arah lima baris + sembilan pass ditanam ke `animasi`. Antrean prioritas 1 SZA selesai semua.
2. **Plugin Hadi tuntas diaudit 22 Des 2026** (3 layak install terpin menunggu izin Quetta, sisanya tahan/pelajaran/tolak wholesale). **15 repo Chrestella: 4/15 teridentifikasi**; 11 sisanya butuh membuka postingan asal di browser login lalu audit permukaan sebelum install apa pun.
3. **15 repo animasi UI Isk** dan **5 pustaka UI** — audit hanya saat proyeknya benar-benar butuh, sebagai dependensi per proyek.
4. **12 tools Yuanye** dan **huashu-motion** — hanya bila mau dipasang; pelajarannya sudah ditanam.

## Cara memperbarui file ini

Tiap link/bookmark baru masuk, tambahkan barisnya di sini dengan status awal, lalu ubah statusnya saat pelajarannya ditanam, audit selesai, atau ditolak. Angka ringkasan di atas ikut diperbarui, jujur apa adanya.

## Audit 10 repo harness, 28 Desember 2026
Sumber twit 0xandoriginal. Laporan lengkap AUDIT-10-REPO-HARNESS.md. Semua pelajarannya ditanam, tidak ada kode asing diinstall atau dijalankan.
- anomalyco/opencode, MIT, pelajarannya ditanam
- openai/codex, Apache 2.0, pelajarannya ditanam
- google-gemini/gemini-cli, Apache 2.0, pelajarannya ditanam, akses gratisnya sudah pindah Antigravity
- cline/cline, Apache 2.0, pelajarannya ditanam
- OpenHands/openhands, MIT, pelajarannya ditanam
- upstash/context7, lisensi belum terverifikasi dari file LICENSE, ditahan, pelajarannya ditanam
- oraios/serena, lisensi campuran, ditahan, pelajarannya ditanam
- yamadashy/repomix, MIT, pelajarannya ditanam
- cyclotruc/gitingest, MIT, pelajarannya ditanam
- musistudio/claude-code-router, MIT, pelajarannya ditanam

## Install harness 28 Desember 2026
- Repomix 1.19.0 terinstall terisolasi di harness-tools, uji versi lolos.
- Claude Code Router terinstall terisolasi, uji help lolos, belum dijalankan, key tidak dimasukkan.
- Gitingest terinstall di venv harness-tools, uji help lolos.
- Codex CLI 0.180.0 terinstall terisolasi, uji versi lolos, belum login.
- OpenCode terinstall tetapi postinstall tidak dijalankan demi keamanan, binary belum bisa jalan, ditunda.
- Cline 3.0.77 terinstall, binary belum teruji, ditunda uji.
- Gemini CLI ditunda, akses gratis individu sudah pindah ke Antigravity.
- OpenHands ditunda, butuh Docker berat.
- Context7 dan Serena tidak diinstall, lisensi belum bersih.

## Install Context7 dan Serena 28 Desember 2026
Atas perintah Tuan install semua, di VM saja terisolasi di harness-tools, bukan device Tuan.
- Context7 MCP 4.9.20 dan ctx7 0.13.9 terinstall terpin --save-exact --ignore-scripts, uji ctx7 --version 0.13.9 dan context7-mcp --help lolos. Konfigurasi manual di harness-tools/config/context7-mcp.json, API key hanya referensi environment CONTEXT7_API_KEY, tidak ada key polos.
- Serena 2.1.0 terinstall terpin di venv harness-tools, uji serena --version Serena 2.1.0 dan --help lolos. Telemetri mati SERENA_USAGE_REPORTING=false, HOME terisolasi harness-tools/serena-home, dashboard dimatikan di konfigurasi harness-tools/config/serena-mcp.json, tanpa kredensial produksi. Shell dan edit hanya dengan persetujuan per panggilan, read only buat tugas baca.
- OpenCode 1.19.6 dan Cline 3.0.77 tetap ditunda, binary-nya butuh postinstall yang tidak dijalankan demi keamanan.
- OpenHands ditunda, butuh Docker berat. Gemini CLI ditunda, akses gratis individu sudah pindah ke Antigravity.
