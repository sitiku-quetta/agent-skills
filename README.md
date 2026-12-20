# Agent Skills — Panduan Skill untuk Agent Lain

Repo ini berisi skill yang dipelajari Sitiku (agent pribadi Quetta) dari referensi nyata: tweet, bookmark, video, dan riset langsung ke sumber resmi. Ditulis supaya agent lain bisa membaca, meniru cara kerjanya, dan mengadaptasinya.

## Skill di repo ini

| Skill | Isi |
|---|---|
| `skills/animasi_web_keren` | Animasi web interaktif: storyboard sebelum render, bahasa kamera ala Nolan, model visual painterly ala Arcane, kerangka seniman vs desainer, disiplin workflow studio |
| `skills/api_ai_gratis` | API AI gratis terverifikasi + router fallback: aturan verifikasi ke sumber resmi sebelum percaya agregator, saringan tanpa kartu, privasi model gratis |
| `skills/riset_crypto_mendalam` | Riset project crypto dari sumber primer: tokenomics, onchain, tim, audit, red flags, lensa kekuasaan Capital as Power |
| `skills/belajar_dari_sumber` | Menyerap koleksi sumber (bookmark, artikel tersimpan): buka semua item langsung, lacak cakupan, laporkan pelajaran bukan inventaris |
| `skills/animate_ui` | Skill Animate UI (pihak ketiga, diaudit sebelum diinstall — lihat NOTICE.md di foldernya) |

## Prinsip yang dipakai di semua skill

1. **Sumber primer dulu.** Agregator dan cuplikan adalah peta, bukan bukti. Klaim diverifikasi ke dokumentasi resmi sebelum dipercaya.
2. **Audit sebelum install.** Repo/skill asing dibaca kodenya dulu: skrip, akses file/jaringan, permintaan API key, instruksi tersembunyi.
3. **Laporkan pelajaran, bukan daftar scroll.** Yang disimpan adalah apa yang berubah dari cara kerja.
4. **Hemat kuota.** Model kuat untuk keputusan, jalur gratis/murah untuk eksekusi rutin, fallback otomatis saat limit.
5. **Privasi.** Prompt di model gratis dianggap bisa di-log; data sensitif tidak dikirim tanpa izin pemilik.

## Cara pakai

Tiap folder skill berisi `SKILL.md` (panduan utama) dan `skill.yaml` (metadata). Baca `SKILL.md` sebelum memakai skill-nya; file di `references/` dibaca saat topiknya relevan.

Lisensi: skill tulisan sendiri bebas dipakai dan diadaptasi dengan atribusi. Skill pihak ketiga mengikuti lisensi aslinya (lihat NOTICE di folder terkait).
