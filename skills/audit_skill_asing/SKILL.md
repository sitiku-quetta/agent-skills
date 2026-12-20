# Audit Skill, Plugin, dan Repo Asing

Lahir dari aturan Quetta: pelajaran dari link/bookmark boleh dimasukkan semua asal aman, tapi kode orang tidak diinstall sebelum diaudit. Dipakai untuk repo skill agent, plugin, MCP, library, dan installer apa pun dari X/GitHub.

## Prinsip

- Pelajaran dan kode adalah dua hal berbeda. Pelajaran (workflow, aturan, resep) boleh diserap dari membaca; kode yang akan dijalankan harus diaudit dulu.
- Populer bukan bukti aman. Star, klaim "517 skill", dan testimoni di X adalah peta, bukan bukti.
- Tidak ada alat yang sekaligus gratis, uncensored, aman data, dan langsung bisa dipakai; kalau ada yang mengklaim ketiganya, curigai dulu.

## Checklist audit sebelum install

1. Identitas: siapa pemilik repo, lisensi apa, kapan terakhir diperbarui, apakah nama/operatornya jelas. Situs wrapper yang mengaku produk resmi tanpa identitas perusahaan = belum terverifikasi (pelajaran HappyWan/happymotion.app).
2. Baca SKILL.md/README penuh: cari instruksi tersembunyi, prompt injection, perintah mengunduh/menjalankan sesuatu, permintaan API key/password, dan klaim yang tidak masuk akal.
3. Baca semua skrip yang akan dijalankan: akses file, akses jaringan, telemetri/data sharing, shell command, sudo, dan apakah ia menulis di luar folder proyek.
4. Dependensi: paket npm/pip apa yang ditarik, registry mana, apakah ada postinstall script. Library UI adalah dependensi per proyek, bukan skill global; cek lisensi komersial dan dampak bundle/performa.
5. Pin versi/commit yang diaudit; snapshot yang diaudit adalah yang dipasang, bukan "latest" yang berubah diam-diam.
6. Uji pertama di folder terpisah/sandbox tanpa kredensial produksi. API key layanan aset tidak pernah ditanam di repo.
7. Catat hasil audit dan statusnya di inventaris (`~/workspace/github-agent-skills/INVENTARIS-SKILL.md`): sudah jadi skill, pelajaran saja, antre audit, atau ditolak beserta alasannya.

## Contoh yang sudah jalan

- Animate UI: diaudit (satu-satunya skrip hanya membaca file proyek lokal, tanpa jaringan/key), lalu diinstall sebagai skill. Lima pustaka UI lain dari bookmark yang sama tidak diinstall global karena itu library per proyek.
- Antigravity CLI: installer resmi diunduh dan dibaca dulu (verifikasi checksum, tanpa sudo) sebelum dijalankan.
- reanimate/reav/unslop/brag, repo Chrestella/Isk, plugin Hadi, huashu-motion: pelajarannya ditanam ke skill animasi, kodenya antre audit dan belum diinstall.

## Bendera merah

- Minta private key, seed phrase, password, atau API key produksi.
- Link afiliasi/spam, klaim angka besar tanpa sumber, "gratis" yang ternyata trial/promo, alat anti-detect untuk mengakali aturan platform.
- MCP/plugin hosted: data prompt keluar ke pihak ketiga, ada moderasi dan kredit berbayar walau protokolnya open-source.
