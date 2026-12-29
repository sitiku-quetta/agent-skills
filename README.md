# Agent Skills — Panduan Skill untuk Agent Lain

Repo ini berisi skill yang dipelajari Sitiku (agent pribadi Quetta) dari referensi nyata: tweet, bookmark, video, dan riset langsung ke sumber resmi. Ditulis supaya agent lain bisa membaca, meniru cara kerjanya, dan mengadaptasinya.

## Skill di repo ini

| Skill | Isi |
|---|---|
| `skills/animasi` | Satu skill animasi dan video: animasi web, video edukasi berbasis kode, produksi video AI, storyboard sebelum render, bahasa kamera ala Nolan, gaya anime, kontinuitas dan verifikasi frame, prompt video enam bagian, pelajaran Remotion |
| `skills/belajar_aktif` | Belajar aktif saat tugas mentok: cek ingatan dulu, cari sumber resmi dengan rahasia dibuang, konfirmasi cara baru sebelum dipakai, catat metode sesudah terbukti, naik jadi skill sesudah pemakaian berulang terverifikasi |
| `skills/tulis_tanpa_rasa_ai` | Mengurangi rasa AI pada tulisan Indonesia: deteksi berlapis, laporkan temuan sebelum menulis ulang, ubahan sekecil mungkin, fakta dan struktur dipertahankan |
| `skills/api_ai_gratis` | API AI gratis terverifikasi + router fallback: aturan verifikasi ke sumber resmi sebelum percaya agregator, saringan tanpa kartu, privasi model gratis |
| `skills/riset_crypto_mendalam` | Riset project crypto dari sumber primer: tokenomics, onchain, tim, audit, red flags, lensa kekuasaan Capital as Power |
| `skills/belajar_dari_sumber` | Menyerap koleksi sumber (bookmark, artikel tersimpan): buka semua item langsung, lacak cakupan, laporkan pelajaran bukan inventaris |
| `skills/animate_ui` | Skill Animate UI (pihak ketiga, diaudit sebelum diinstall — lihat NOTICE.md di foldernya) |
| `skills/strategi_trading_memecoin` | Entry sabar di retest, sizing dari likuiditas, ladder take-profit, paper trading; wallet khusus, tanpa private key |
| `skills/audit_skill_asing` | Audit skill/plugin/repo asing sebelum install: skrip, jaringan, permintaan key, instruksi tersembunyi |
| `skills/validasi_bisnis_konten` | Validasi kas sebelum skala, yield bersih vs pembanding aman, saring klaim penghasilan konten/tools |
| `skills/bereskan_sesi_login` | Membereskan hambatan login/sesi/approval sendiri sampai mentok di langkah yang memang cuma pemilik akun yang bisa |
| `skills/ui_ux_pro_max` | Skill UI/UX Pro Max inti (pihak ketiga, diaudit sebelum diinstall — lihat NOTICE.md dan LICENSE di foldernya; tanpa CLI dan API berbayar) |
| `skills/cek_skill_sebelum_eksekusi` | Gerbang skill sebelum eksekusi, prinsip desain, tujuan proyek, riset empiris umum |
| `skills/komunikasi_natural` | Komunikasi natural ke pemilik, ngobrol kayak orang bukan laporan |
| `skills/nuwa` | Skill Nuwa (pihak ketiga, diaudit sebelum diinstall — lihat NOTICE.md dan LICENSE di foldernya; tanpa examples): mendistilasi cara berpikir seseorang jadi sistem yang bisa dipakai |

Status penyerapan semua link/bookmark (yang jadi skill, pelajarannya ditanam, antre audit, ditolak) dicatat di [INVENTARIS-SKILL.md](INVENTARIS-SKILL.md).

## Prinsip yang dipakai di semua skill

1. **Sumber primer dulu.** Agregator dan cuplikan adalah peta, bukan bukti. Klaim diverifikasi ke dokumentasi resmi sebelum dipercaya.
2. **Audit sebelum install.** Repo/skill asing dibaca kodenya dulu: skrip, akses file/jaringan, permintaan API key, instruksi tersembunyi.
3. **Laporkan pelajaran, bukan daftar scroll.** Yang disimpan adalah apa yang berubah dari cara kerja.
4. **Hemat kuota.** Model kuat untuk keputusan, jalur gratis/murah untuk eksekusi rutin, fallback otomatis saat limit.
5. **Privasi.** Prompt di model gratis dianggap bisa di-log; data sensitif tidak dikirim tanpa izin pemilik.

## Cara pakai

Tiap folder skill berisi `SKILL.md` (panduan utama) dan `skill.yaml` (metadata). Baca `SKILL.md` sebelum memakai skill-nya; file di `references/` dibaca saat topiknya relevan.

Lisensi: skill tulisan sendiri bebas dipakai dan diadaptasi dengan atribusi. Skill pihak ketiga mengikuti lisensi aslinya (lihat NOTICE di folder terkait).
