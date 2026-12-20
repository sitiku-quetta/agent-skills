# Animasi Web Keren

## Rancang dulu sebelum ngoding

- Tangkap konsep, suasana, warna, teks, dan interaksi yang user mau dalam satu kalimat ringkas sebelum menulis kode.

- Pilih teknik paling ringan yang mencapai efeknya, mulai dari CSS murni, lalu SVG, lalu canvas 2D, dan WebGL hanya bila efeknya memang butuh 3D atau partikel masif.

- Rancang satu momen hero yang kuat dan dua atau tiga gerakan pendukung, bukan semua elemen bergerak sekaligus.

- Hormati `prefers-reduced-motion`, sediakan kontrol jeda untuk animasi panjang, dan jaga kontras teks tetap terbaca di atas gerakan.

## Model animasi ala Arcane

- Baca `references/arcane-style.md` di folder skill ini sebelum merancang model animasi, dan gabungkan hybrid painterly Arcane dengan bahasa kamera action Nolan untuk karya orisinal.

- Bangun karakter dan lingkungan sebagai volume 3D atau 2.5D bertekstur lukisan tangan, dengan sapuan kuas terlihat, outline bervariasi, background impresionistik, dan titik aksi yang lebih tajam.

- Jalankan karakter dengan gerak halus dan ekspresi mikro, sedangkan efek tangan seperti asap, ledakan, dan percikan memakai ritme frame lebih kasar, smear frame, dan impact frame pada momen action.

- Tulis color script per scene sebelum produksi, batasi tiap scene pada tiga keluarga hue utama dengan proporsi kira kira 60, 30, dan 10, dan beri tiap lokasi serta emosi identitas warna yang konsisten.

- Eksplorasi palet mengikuti kondisi dan aksi scene, jembatani perubahan antar scene dengan hue atau sumber cahaya yang sama, dan jaga aksen paling jenuh hanya untuk titik cerita terpenting.

- Perlakukan grading Nolan sebagai disiplin kontras, bayangan, dan cahaya termotivasi, bukan palet tetap yang wajib dipakai di semua scene.

## Seniman vs desainer (pelajaran video Ngelantur, 20 Desember 2026)

Sumber: "SENIMAN VS DESIGNER" — Ngelantur Indonesia (youtube.com/shorts/gDLIRJ0S6A8). Kerangka: seniman mementingkan estetika (Ridley Scott: emosi dan suasana dulu, dunia hidup dan kotor — debu, keringat, darah), desainer mementingkan fungsi (Christopher Nolan: visual dirancang langsung terbaca, siluet jelas, detail kecil tidak penting, readability tinggi).

- Fondasi desainer tidak boleh dikorbankan: siluet karakter dan aksi harus terbaca dalam sekali lihat, bahkan sebagai bayangan hitam; uji tiap pose kunci sebagai siluet sebelum menambah detail.
- Jiwa seniman diletakkan di tempat yang tepat: tekstur, kekotoran, sapuan kuas, dan atmosfer (gaya Arcane) menghidupkan adegan, tapi tidak boleh mengaburkan siluet, arah aksi, atau titik cerita.
- Terlalu bersih adalah kegagalan juga (contoh Dunkirk dalam video): kerapian fungsional tanpa tekstur terasa steril; tambahkan kekotoran termotivasi — debu, asap, goresan, cuaca — yang berasal dari dunia adegan.
- Urutan kerja: kunci fungsi dulu (storyline, storyboard, siluet, keterbacaan), baru lapisi estetika (tekstur painterly, grading, atmosfer). Membalik urutan ini menghasilkan karya yang tidak terbaca dan tidak hidup sekaligus — kegagalan duel pedang versi 1–3.
- Saat menilai hasil, tanyakan dua hal terpisah: apakah ini terbaca seperti desainer, dan apakah ini hidup seperti seniman? Keduanya harus lolos.

## Bangun dan uji

- Buat animasi sebagai artefak web mandiri satu file bila memungkinkan, tanpa dependency eksternal yang tidak perlu.

- Pakai `requestAnimationFrame` untuk gerakan berbasis JavaScript dan hentikan loop saat tab tidak terlihat.

- Batasi jumlah partikel dan ukuran canvas mengikuti perangkat, dan uji tampilan di lebar ponsel dan desktop.

- Buka hasil akhir dan periksa sendiri sebelum menyerahkan, lalu perbaiki gerakan yang patah, teks yang tertutup, atau tombol yang tidak bisa diklik.

- Serahkan hasil sebagai artefak atau file yang bisa langsung dibuka user, disertai satu kalimat cara berinteraksi dengannya.

## Hemat token

- Pakai ulang template dan komponen animasi yang sudah pernah dibuat di workspace sebelum menulis dari nol.

- Ubah file yang sudah ada dengan edit kecil terarah untuk revisi, dan jangan generate ulang seluruh file hanya untuk mengganti warna, kecepatan, atau teks.

- Pisahkan pekerjaan menjadi kerangka, gaya visual, dan logika gerakan, lalu kerjakan dan uji satu bagian dalam satu waktu.

- Bila router model gratis di `~/workspace/free-ai-apis/` sudah terkonfigurasi dengan key user, delegasikan draf kode rutin dan variasi kecil ke model gratis lewat router itu, dan simpan penilaian desain serta review akhir untuk Muse.

- Jangan kirim kode privat, data user, atau rahasia apa pun ke provider API gratis tanpa izin user, karena provider gratis dapat mencatat prompt.

- Bila router belum terkonfigurasi, kerjakan langsung dengan cara hemat di atas dan jangan jadikan ketiadaan router sebagai alasan berhenti.

## Bahasa kamera ala Nolan

- Baca `references/nolan-cinematography.md` di folder skill ini sebelum merancang animasi atau video bergaya sinematik, dan ikuti pola wide shot, close-up, sudut, cahaya, dan transisinya.

- Mulai dari extreme wide shot yang mengerdilkan karakter di lingkungan besar, lalu dekati perlahan ke medium shot, dan simpan close-up hanya untuk titik emosi atau keputusan penting.

- Pakai low angle untuk kuasa dan ancaman, high angle untuk kerentanan, eye level tracking untuk rasa subjektif, dan arc shot mengelilingi karakter diam untuk ketegangan.

- Bangun cahaya dari satu sumber utama yang terlihat masuk akal di adegan, datangkan dari samping agar sebagian wajah jatuh ke bayangan, dan tambahkan rim light tipis untuk memisahkan subjek dari background.

- Hubungkan transisi dengan jembatan visual, aksi, tema, atau suara, potong sebelum payoff selesai bila ada lini paralel, dan hindari efek transisi dekoratif tanpa motif.

- Jaga gerakan kamera minimal dan bermotif, dan terjemahkan push in lambat, arc, dan parallax ke bahasa animasi web atau video berbasis kode.

- Grade warna ala Nolan dengan saturasi tertahan, hitam pekat, highlight lembut, grain halus, dan ketegangan amber hangat melawan biru baja yang berasal dari sumber cahaya nyata, bukan LUT teal oranye dekoratif.

- Rancang soundtrack epik ala Hans Zimmer dari motif dua sampai empat nada yang berulang, ostinato, detak waktu, riser Shepard, crescendo panjang, dan resolusi yang ditahan sampai puncak, memakai musik orisinal atau berlisensi jelas.

## Pipeline ala studio video

- Tulis storyboard ringkas sebelum render, berisi urutan shot atau adegan, jenis shot, gerakan kamera, cahaya, dan performa atau ekspresi yang diinginkan.

- Terapkan prinsip gerak klasik seperti antisipasi, overshoot, follow-through, dan settle secara eksplisit pada timing dan easing, agar elemen masuk dan keluar tidak terasa kaku.

- Pisahkan kerja deterministik berbasis kode dari generate AI yang mahal, dan pakai kode untuk subtitle per frame, judul dengan pegas, zoom, dan animasi data yang harus presisi.

- Untuk video pendek berbasis kode, pertimbangkan Remotion dan skill resminya, dan periksa syarat lisensinya sebelum pemakaian komersial.

- Selaraskan potongan dan transisi ke ketukan musik dengan deteksi BPM dan beat, misalnya memakai librosa, bukan menebak posisi transisi.

- Ambil musik dan efek suara hanya dari sumber berlisensi jelas seperti Openverse, periksa lisensi tiap berkas, dan catat sumber serta atribusinya.

- Setelah render, ekstrak frame atau screenshot pada momen kunci dan periksa wajah, pakaian, gerakan, transisi, dan keterbacaan teks satu per satu sebelum menyerahkan hasil.

- Minta konfirmasi user atas storyboard sebelum generate yang mahal, batasi jumlah iterasi buat ulang, dan berhenti untuk melapor bila batas itu tercapai agar kuota tidak terbakar.

- Pilih hanya alat yang relevan dengan skenario dan lingkungan user, dan hindari memasang alat yang fungsinya tumpang tindih.

## Disiplin workflow ala huashu-motion (pelajaran 18 Desember 2026)

- Tawarkan dua atau tiga arah kreatif singkat dan minta user memilih sebelum produksi apa pun yang mahal, jangan langsung generate dari satu tebakan.

- Kunci storyline satu busur utuh sebelum storyboard: alasan konflik, taruhan, dan perubahan di akhir. Daftar jurus atau daftar adegan bukan storyline.

- Tulis skor musik bersamaan dengan storyboard, bukan ditempel di akhir, dan letakkan efek suara tepat pada frame benturan atau pendaratan visual.

- Revisi bersifat lokal per frame atau per klip: user menunjuk bagian yang salah, hanya bagian itu yang diubah, jangan render atau generate ulang seluruh karya.

- Jaga kontinuitas antar klip generate dengan memakai frame terakhir klip sebelumnya sebagai frame awal klip berikutnya, agar posisi, arena, dan cahaya tidak meloncat.

- Utamakan produksi deterministik berbasis kode dan lokal bila kualitasnya cukup, karena biayanya nyaris nol dan tidak ada data yang keluar; pakai generator video AI hanya untuk gerak karakter yang memang tidak bisa digambar kode.

- Jangan memasang skill, plugin, atau paket dari repo asing tanpa mengaudit kodenya dulu, sekalipun populer di X atau GitHub.

## Pelajaran skill video dari bookmark Quetta (20 Desember 2026)

Sumber: postingan SZA (reanimate, reav, unslop, brag), Chrestella (15 repo script-to-export), Isk (15 repo animasi UI), Yuanye (studio video), Hadi (plugin). Pelajarannya diambil, repo asingnya TIDAK diinstall tanpa audit kode penuh (SKILL.md + semua script, pin commit, uji di sandbox tanpa kredensial, waspadai prompt injection di README).

- Bedah referensi sebelum meniru (pola reav): analisis video acuan per timecode — hook, pacing, edit, kamera, look, teks, sound — lalu tulis recipe-nya (shot list + aturan) sebelum produksi. Prinsip saja, jangan menyalin karya orang.
- Verifikasi lawan referensi (pola reanimate): ukur timing/easing/posisi dari referensi, bangun ulang, render, lalu bandingkan frame/side-by-side sampai geraknya mendekati target; jangan mengklaim mirip tanpa perbandingan visual.
- Audit anti "AI-looking" (pola unslop): periksa UI/animasi dari tells generik (gradien ungu, glow, emoji sebagai label, spacing generik) dalam mode report-only dulu; perbaikan terarah per temuan, bukan redesign membabi buta.
- Video launch pendek (pola brag): inspect proyek → rencanakan beat 15–25 detik → compose → render → validasi; musik/SFX beat-locked; klaim marketing di video wajib diverifikasi, lisensi musik/aset diperiksa per berkas.
- Pipeline script-to-export (pola Chrestella): pisahkan tahap PLAN (prompt terstruktur, storyboard, bahasa sinematik) → GENERATE (Remotion/Manim/Motion Canvas/Revideo/HyperFrames) → ASSETS (voice, musik, SFX berlisensi) → EDIT (ffmpeg, auto-editor, Whisper untuk subtitle) → MEASURE (riset referensi, analitik). API key layanan aset tidak pernah ditanam di repo; biaya dan lisensi dicek sebelum pakai.
- Library animasi UI (Motion, Anime.js, Remotion) adalah dependensi proyek, bukan skill agent; periksa lisensi komersial dan dampak bundle/performa sebelum memasang.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
