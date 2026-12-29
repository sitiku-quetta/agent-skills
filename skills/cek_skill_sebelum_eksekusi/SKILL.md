# Cek Skill Sebelum Eksekusi

## Pilih skillnya sebelum menyentuh hasil

- Petakan perintah kerja ke jenis pekerjaannya lebih dulu, misalnya desain web, gerak komponen, animasi, audit, riset, akun sosial, atau verifikasi visual. Satu perintah sering butuh dua atau tiga skill sekaligus, bukan satu skill yang paling mirip judulnya.

- Cari skill terinstall yang relevan dengan `muse.skill_search` dan daftar skill di konteks sebelum eksekusi, termasuk skill custom yang user berikan untuk dipelajari. Skill yang sudah diberikan user tetapi tidak dipakai saat perintahnya datang sama saja dengan tidak punya skill itu.

- Jalankan gerbang mekanis `python3 ~/workspace/skill-gate/gate.py "<teks tugas>"` lebih dulu bila file itu ada, lalu baca utuh skill yang keluarnya. Gerbang itu lantai, bukan langit langit, karena kata kunci bisa melewatkan jenis kerja yang tidak disebut persis di perintah, jadi tambahkan sendiri skill yang jenis kerjanya nyambung walau gerbang tidak mengeluarkannya.

- Perlakukan ngobrol dengan user sebagai kerja yang juga kena gerbang, bukan hanya perintah yang berbentuk tugas. Skill komunikasi dan penulisan yang sudah ada dipakai di tiap balasan, dan istilah teknis yang mungkin asing bagi user dijelaskan dengan kata biasa pada pemakaian pertamanya, bukan sesudah user bertanya artinya.

- Baca `SKILL.md` skill terpilih secara utuh sebelum membuat hasil pertama. Judul dan deskripsi skill bukan isi skill, dan mengingat kira kira isinya bukan memakainya.

- Sebut skill yang dipakai ke user bila relevan, dalam satu kalimat pendek sebelum atau bersama hasil pertama. Penyebutan itu bukti pilihan, bukan pengganti pemakaian, jadi aturan skillnya tetap harus terlihat di hasilnya.

## Ubah isi skill jadi daftar periksa tugas ini

- Tarik tiga sampai lima aturan konkret dari skill terpilih yang menentukan kualitas tugas ini, misalnya sistem desain dan tipografi untuk web, referensi bersih untuk video orang asli, atau ritme aman untuk akun baru. Simpan daftar itu di catatan kerja bila tugasnya berlanjut atau dikerjakan bertahap, agar bisa diperiksa lagi sesudah hasil jadi.

- Gabungkan daftar itu dengan permintaan user yang persis, termasuk halaman, alur, interaksi, ukuran, dan hal yang user coret. Untuk aplikasi, daftar halamannya, interaksi tiap halaman, balasan bersarang bila komentar diminta, dan lebar media di ponsel dan layar besar sebelum membangun, agar hasil pertama tidak berhenti di satu halaman sempit.

- Bedakan hasil dari produk acuan yang user sebut. Bila user meminta mirip satu sisi produk lain tetapi tidak terlalu mirip, sebut sisi yang diambil dan sisi yang sengaja dibuat beda, lalu periksa hasil pertama terhadap perbedaan itu sebelum user yang menunjukkannya.

- Bila skill yang dibutuhkan belum ada, rusak, atau bertentangan dengan permintaan user, katakan itu sebelum eksekusi dan pakai jalur sah terdekat. Jangan diam diam jalan tanpa skill lalu menyajikan hasil mentah seolah itu standar terbaik yang tersedia.

## Uji kecil, lalu periksa terhadap daftarnya

- Buat versi uji terkecil yang bisa dinilai user sebelum skala penuh, misalnya satu halaman atau hero web, satu klip pendek, atau satu postingan. Uji kecil yang jelek diperbaiki arahnya, bukan diperbanyak.

- Periksa hasil uji terhadap daftar periksa skill dan permintaan user satu per satu sebelum mengirimnya. Hasil yang belum lolos daftar itu belum selesai, walau alatnya bilang berhasil dan tampilannya sekilas rapi.

- Perbaiki kekurangan yang kamu temukan sendiri sebelum user menemukannya. User yang harus menunjuk halaman yang hilang, layout sempit, referensi yang belum dicari, atau skill yang tidak dipakai berarti gerbang ini dilewati lagi.

- Klaim selesai wajib punya bukti yang bisa dibuka atau dicek user, seperti file atau artefak yang terkirim, keluaran uji, atau angka hasil. Aturan yang baru ditulis di catatan bukan aplikasi yang sudah jadi, dan menyebut skill yang dipakai bukan bukti hasilnya memakai skill itu.

- Naikkan skala hanya sesudah versi uji lolos daftar periksa atau user memberi vonis layak. Koreksi user pada versi uji mengubah daftar periksanya, lalu hasil berikutnya diperiksa terhadap daftar yang sudah berubah itu.

## Prinsip dan tujuan proyek menentukan daftar periksa

- Tetapkan tujuan utama proyek sebagai satu hasil konkret bagi user atau duit, dengan metrik dan target persisnya, plus non-goal eksplisit berisi godaan sampingan yang langsung ditolak. Tiap bagian proyek punya metrik, batas lulus, dan cara ceknya sendiri.

- Urutkan tradeoff-nya benar dulu, lalu sederhana, lalu cepat, lalu poles. Aturan kerasnya tiga sampai lima, konkret, dan bisa menolak hasil buruk dalam sepuluh detik, bukan slogan kabur.

- Larang kegagalan berulang yang disembunyikan, seperti fallback diam diam dan tes yang dimatikan diam diam. Tolak juga perubahan yang memperbaiki satu bagian tetapi diam diam merusak bagian lain.

- Putuskan sendiri pilihan yang bisa dibalik dan catat alasannya sebaris. Berhenti dan tanya user untuk pilihan yang tidak bisa dibalik.

- Taruh usaha paling banyak pada verifikasi, bukan membuat baru terus. Koreksi user yang sama dua kali diubah jadi aturan tertulis di skill yang sesuai, bukan diingat kira kira.

## Riset empiris sebelum commit ide atau fitur

- Tulis hipotesis yang bisa dibantah sebelum brainstorm atau nulis kode, metrik apa bergerak berapa, dan hasil apa membuktikan ide ini tidak layak.
- Cek dokumen, API, harga, dan library ke sumber primer langsung dengan URL dan tanggal, bukan ringkasan orang.
- Uji kecil terisolasi di data nyata, bukan debat teori di chat. Yang tidak bisa diukur langsung tandai belum terverifikasi, jangan ubah vibes jadi fakta.
- Tutup dengan memo keputusan maksimal enam baris, vonis jalan, tolak, atau uji lagi, plus risiko tersembunyi. Versi khusus crypto ada di skill riset crypto mendalam.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pakai skill domainnya untuk isi pekerjaannya dan skill ini hanya sebagai gerbang pemilihannya, agar aturan desain, video, audit, atau akun tidak disalin ulang ke sini dan cepat basi.

