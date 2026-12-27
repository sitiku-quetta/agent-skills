# Animasi

## Rancang dulu sebelum ngoding

- Tangkap konsep, suasana, warna, teks, dan interaksi yang user mau dalam satu kalimat ringkas sebelum menulis kode.

- Pilih teknik paling ringan yang mencapai efeknya, mulai dari CSS murni, lalu SVG, lalu canvas 2D, dan WebGL hanya bila efeknya memang butuh 3D atau partikel masif.

- Rancang satu momen hero yang kuat dan dua atau tiga gerakan pendukung, bukan semua elemen bergerak sekaligus.

- Hormati `prefers-reduced-motion`, sediakan kontrol jeda untuk animasi panjang, dan jaga kontras teks tetap terbaca di atas gerakan.

## Model animasi: gaya anime (keputusan Quetta, 20 Desember 2026)

- Quetta membatalkan model Arcane: animasi berikutnya memakai gaya anime — cel shading bersih, outline tegas, ekspresi anime, gerak keyframe anime (smear, impact frame, hold pose), digabung bahasa kamera action Nolan untuk karya orisinal. `references/arcane-style.md` tinggal arsip pelajaran, bukan model utama lagi.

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
- Audit anti "AI-looking" (pola unslop, adaptasi dari heydamir/unslop CC BY 4.0, audit tuntas 21 Des 2026 commit `7b01aa9`, cukup pelajarannya tidak diinstall): periksa UI/animasi dari tells generik (gradien ungu, glow, emoji sebagai label, spacing generik) dalam mode report-only dulu; perbaikan terarah per temuan, bukan redesign membabi buta. Sebelum edit, kunci arah lima baris dari produknya sendiri — produk untuk siapa, karakter dua-tiga kata konkret (bukan "clean/modern/premium"), dunia/material alaminya, satu-dua momen yang membawa warna, satu detail signature — lalu tunjukkan audit + arah dan tunggu persetujuan sebelum mengubah. Perbaiki per pass berurutan ke seluruh layar: spacing, color, icons, copy, type, layout, details, visuals, motion; chrome tetap tenang, kekayaan visual ditaruh di satu-dua momen konten, bukan disebar ke background/tombol/label. Layar yang sudah bagus jangan diubah demi terlihat beda, cukup dua-tiga refinement kecil.
- Video launch pendek (pola brag): inspect proyek → rencanakan beat 15–25 detik → compose → render → validasi; musik/SFX beat-locked; klaim marketing di video wajib diverifikasi, lisensi musik/aset diperiksa per berkas.
- Pipeline script-to-export (pola Chrestella): pisahkan tahap PLAN (prompt terstruktur, storyboard, bahasa sinematik) → GENERATE (Remotion/Manim/Motion Canvas/Revideo/HyperFrames) → ASSETS (voice, musik, SFX berlisensi) → EDIT (ffmpeg, auto-editor, Whisper untuk subtitle) → MEASURE (riset referensi, analitik). API key layanan aset tidak pernah ditanam di repo; biaya dan lisensi dicek sebelum pakai.
- Library animasi UI (Motion, Anime.js, Remotion) adalah dependensi proyek, bukan skill agent; periksa lisensi komersial dan dampak bundle/performa sebelum memasang.
- Enam pustaka UI dari bookmark Isk (20 Des 2026): Animate UI satu-satunya skill agent sungguhan dan sudah diaudit lalu diinstall sebagai skill `animate_ui`. Lima lainnya — React Bits, Aceternity UI, Motion Primitives, Cult UI, libraries.dev — adalah pustaka komponen/direktori per proyek: pakai sebagai dependensi proyek bila cocok, audit dan cek lisensinya dulu (skill `audit_skill_asing`), dan jangan sambungkan MCP yang dokumentasinya belum jelas (MCP React Bits dan Cult UI mengembalikan 404 saat dicek 20 Des 2026).
- Lima belas repo animasi UI Isk yang lain dan lima belas repo script-to-export Chrestella: nama persisnya belum tercatat lengkap di catatan kita, jadi statusnya antre identifikasi + audit di inventaris, bukan dianggap sudah terserap.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Pelajaran bookmark 21 Desember 2026 (Cinetic, UI/UX Pro Max, humor minimalis)

Sumber: bookmark X terbaru Quetta. Repo Cinetic ditahan (kit Remotion besar, ambil aset dari banyak host, lisensi Remotion terpisah), UI/UX Pro Max lolos audit terbatas; pelajarannya ditanam di sini, kodenya menunggu izin salin snapshot terpin.

- Film produk harus terbaca tanpa suara: satu subjek dan satu hal untuk dibaca per shot, beat baru tiap 0,8–2,2 detik, setiap aksi menunjukkan sebelum–kontak–respons, dan hold yang tidak ada isinya adalah cacat (pola Cinetic).
- Gerak tidak pernah berhenti mati: pendaratan punya ekor panjang, hold punya drift/idle pelan, kurva eksponensial (masuk cepat, menetap lama), tanpa ramp linear dan tanpa pop satu frame; nilai gerak di frame berjalan, bukan dari contact sheet.
- Satu dunia visual: satu palet, satu suara tipografi, satu material, satu motif tanda tangan yang membuka, menyambung, dan menutup film. Humor desain minimalis bekerja dengan cara yang sama: satu ide visual bersih yang langsung terbaca, bukan dekorasi bertumpuk.
- Suara dirancang bersama gambar: bed musik berlisensi masuk bersama ide pertama, SFX kering dan sedikit, transiennya mendarat tepat di peristiwa visual; lisensi musik/aset dicek per berkas sebelum pakai.
- Prioritas UI sebelum estetika (pola UI/UX Pro Max): aksesibilitas (kontras 4,5:1, navigasi keyboard, label) dan target sentuh ≥44×44px mengalahkan gaya; animasi menyampaikan makna dan kontinuitas spasial, bukan satu durasi untuk semua transisi, dan reduced-motion selalu dihormati.

## Video edukasi vertikal berbasis kode (pelajaran skill-video-muse.md, 27 Desember 2026)

Sumber file dari twit AylaHusnah sudah diaudit isinya. File itu panduan kemampuan dan menu prompt, bukan skill eksekusi dan bukan kode yang perlu diinstall. Pelajaran yang ditanam di sini, bukan dipasang sebagai skill terpisah karena tumpang tindih dengan skill ini.

- Jalur ini untuk video pendek edukasi atau hiburan yang digambar dan dianimasikan lewat kode lalu dirender jadi MP4, format vertikal 1080x1920 dan durasi nyaman 50 sampai 90 detik. Keunggulannya teks, angka, posisi, dan revisi terkendali. Batasnya jelas, hasil kode tidak menyerupai footage kamera asli dan tidak menggantikan generator video untuk gerak karakter realistis, duel pedang berbobot, atau hook dewasa.
- Menu gaya yang bisa ditawarkan sebelum produksi: minimalis, flat vector, infografis, pixel art, motion graphics, sinematik, peta sejarah, fakta unik, 3D low poly, dialog dua suara, satisfying, whiteboard, dan isometrik. User cukup memberi topik, gaya, dan durasi, tetapi arah kreatif tetap dikunci sebelum render mahal.
- Narasi direkam satu take utuh lalu dipotong per adegan di titik hening agar suara konsisten. Bahasa Indonesia polos, satu intonasi, dan rekaman diperiksa dari selip aksen pada kata serapan serta angka.
- Layar bersih tanpa caption suara sebagai default, hanya label kecil bila membantu. Pengecualian hanya gaya yang memang berbasis teks besar seperti fakta unik dan peta sejarah.
- Item yang sudah muncul menetap dan tidak berkedip saat adegan berganti. Item baru ditambahkan di sampingnya, tanpa hilang muncul atau transisi wipe yang merusak kontinuitas.
- Setiap kalimat mendapat perubahan visual baru. Satu gambar diam ditemani narasi panjang adalah kegagalan, bukan video edukasi yang hidup.
- Tata letak dijaga konsisten, tidak bertumpuk, tidak menimpa label, dan tidak terpotong tepi layar. Klaim manusia atau objek realistis dalam gaya gambar harus dibuktikan dari frame hasil render, bukan dijanjikan dari menu gaya.
- Fakta, angka, dan tanggal diverifikasi dari sumber langsung sebelum produksi. Teori disajikan sebagai teori.
- Sebelum dikirim, frame tiap adegan, ejaan label, dan audio diperiksa satu per satu, lalu file dikompres agar ringan dikirim lewat chat dan dipastikan bisa dibuka.
- Teknologi yang disebut sumber adalah Remotion, Three.js, Blender, Manim, Motion, Anime.js, Lottie, dan ffmpeg. Itu daftar alat, bukan izin install. Lisensi, dependensi, dan kebutuhan proyek tetap diaudit dulu, terutama Remotion untuk pemakaian komersial.

## Produksi video AI

Pelajaran dari duel pedang yang ditolak Quetta, riset generator gratis, dan tes HappyWan. Bagian ini untuk video hasil generator AI dan pilihan jalurnya, digabung ke skill animasi agar satu folder saja.

### Urutan yang tidak boleh dibalik

1. Storyline satu busur utuh dikunci dan disetujui dulu: alasan konflik, taruhan, perubahan di akhir. Daftar jurus/adegan bukan storyline — itu kegagalan versi Flow.
2. Storyboard per beat disetujui sebelum kredit dibakar. Musik ditulis bersama storyboard, SFX di frame benturan.
3. Baru generate. Revisi lokal per klip, bukan generate ulang semuanya.
4. Kontinuitas: frame terakhir klip sebelumnya jadi frame awal klip berikutnya, supaya posisi, arena, dan cahaya tidak meloncat.
5. Verifikasi hasil dengan mengekstrak frame momen kunci dan memeriksa wajah, outfit, gerak, dan keterbacaan sebelum menyerahkan. Pastikan file benar-benar muncul/bisa dibuka saat dikirim; kalau lampiran gagal, langsung beri jalur link.

### Memilih jalur generator

- Google Flow (Veo 3.1 Lite) jalur terpilih saat ini: kredit gratis harian, tanpa kartu; cek saldo dan jam sibuk sebelum generate, sisakan kredit untuk satu retry. Prompt mengunci wajah/outfit, jumlah karakter persis, tanpa morphing/dialog/teks, efek terlokalisasi, bobot/recoil, tanpa whiteout.
- Generator gratis lain (Kling, Dreamina/Seedance, PixVerse, Hailuo): angka kredit dan watermark berubah-ubah dan sering beda per negara; verifikasi ulang sebelum menjanjikan apa pun.
- Muse Video: ditolak eksplisit karena negara/wilayah akun; pembatasan menetap, jangan retry seolah akan berubah.
- Wrapper pihak ketiga (contoh happymotion.app yang mengaku HappyWan): perlakukan sebagai belum terverifikasi sampai identitas operator dan afiliasinya jelas. Kredit sambutan sekali pakai bukan jalur produksi.
- Lokal (Wan 2.2/ComfyUI, FramePack, HunyuanVideo): paling aman data dan tanpa moderasi, tapi butuh GPU. Mesin Sitiku tidak punya GPU; laptop Quetta Lenovo LOQ 15 IRX9 dengan RTX 4060 dan RAM 12GB bisa dipertimbangkan untuk klip pendek, tetapi RAM tetap bottleneck dan hasil harus diuji sebelum dijanjikan. Jalur ini diparkir sampai Quetta membukanya lagi.

### Kejujuran kualitas

- Slideshow keyframe dengan gerakan kamera bukan animasi; jangan menyebutnya animasi.
- Gerak generik tanpa bobot, kontinuitas loncat, dan rasa "AI banget" adalah kegagalan, bukan selera. Diagnosis sendiri akar masalahnya sebelum membuat versi berikutnya.
- Model visual yang berlaku gaya anime dengan bahasa kamera Nolan. Janjikan yang bisa dibuktikan dari klip tes, bukan kualitas studio yang belum terbukti.

### Prompt video dan verifikasi frame

Pelajaran 27 Desember 2026 dari muse-video-prompt-skill dan skill resmi Remotion. Preferensi bahasa Mandarin dan dialog Taiwan dari pembuat sumber dibuang. Bahasa mengikuti Quetta dan audiensi video.

- Tulis prompt dalam enam bagian yang jelas, subjek dan identitas yang dikunci, aksi dan bobot gerak, kamera dan lensa, cahaya dan warna, lingkungan dan kontinuitas, durasi dan larangan. Prompt yang sudah dikunci Quetta dipakai apa adanya, jangan ditulis ulang diam diam.
- Durasi target selalu ditulis di prompt. Tidak ditulis, generator memilih durasi bawaan dan ritme adegan terkompres. Video panjang dipecah per beat, tiap segmen satu prompt sendiri, frame akhir segmen sebelumnya jadi acuan segmen berikutnya, lalu segmen disambung dan file segmen tetap disimpan.
- Teks murni didahulukan. Gambar referensi dipakai sesudah file dipastikan ada, namanya sederhana, dan identitas yang harus dipertahankan ditulis eksplisit. Jangan menjanjikan wajah terkunci atau referensi pasti mirip, itu batas model dan harus disebut sebelum generate.
- Setiap segmen diverifikasi dengan frame yang diekstrak dari momen kunci. Periksa wajah, outfit, jumlah karakter, gerak, kontinuitas, dan keterbacaan cerita. Video yang belum dilihat framenya tidak disebut tidak ada masalah.
- Audio, gerak bibir, dan detail gerak yang tidak bisa diperiksa Sitiku disebut apa adanya dan diserahkan ke penilaian Quetta. Jangan mengarang isi gambar atau suara yang belum diverifikasi.
- Durasi hasil diperiksa dari file aslinya, bukan dari angka yang ditulis di prompt. Prompt meminta durasi tertentu tidak membuktikan hasil akhirnya sama.
- Tiap percobaan dicatat sebagai kartu kasus singkat, inti prompt, hasil, penyimpangan, dan pelajarannya. Percobaan berikutnya mengubah satu variabel dari kartu itu, bukan mengulang permintaan gagal yang sama.
- Penolakan wilayah atau akun dan penolakan pemeriksaan keamanan tidak diatasi dengan mengganti parameter berulang. Antrean penuh dan server sibuk adalah keadaan sementara, perlakuannya beda dari penolakan menetap.
- Remotion adalah jalur video berbasis kode, bukan generator realistis. Pelajaran resminya, buka pratinjau Studio sebelum membangun komposisi, render hanya bila Quetta eksplisit meminta ekspor, sebutkan komposisi yang dirender, caption diproses sebagai data berwaktu mulai dan selesai, dan lisensi Remotion diperiksa sebelum pemakaian komersial. Remotion dan skillnya belum diinstall, menunggu keputusan Quetta sesudah audit lisensi dan dependensi.
