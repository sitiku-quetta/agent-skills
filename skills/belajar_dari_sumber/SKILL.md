# Belajar dari Sumber yang Diberikan User

## Inventaris dulu, klaim belakangan

- Hitung seluruh koleksi sebelum membaca mendalam, yaitu setiap bookmark, artikel tersimpan, atau situs tertaut yang ditunjuk user, dan jadikan total itu penyebut untuk semua klaim progres. Bila platform tidak menampilkan total, misalnya daftar bookmark yang dimuat bertahap, nyatakan total belum diketahui dan hitung item sambil menyusuri daftar sampai ujungnya terkonfirmasi, bukan mengarang penyebut.

- Simpan ledger berjalan di file workspace dengan satu baris per item berstatus belum dibaca, dibuka, dibaca, terblokir, atau dilewati beserta alasannya, dan satu baris celah untuk tiap segmen yang terlewat, agar sesi yang terputus atau login yang hilang dilanjutkan dari jangkar terakhir yang selesai, bukan diulang atau ditebak.

- Tandai login yang hilang, paywall, dan tautan mati sebagai item terblokir di ledger, lalu lanjutkan ke item yang masih bisa dijangkau.

## Susuri daftar virtualisasi dengan jangkar, dan buktikan sesinya

- Perlakukan nomor urut sebagai hitungan sementara yang bisa bergeser, karena item baru yang ditambahkan user di teratas menggeser semua nomor di bawahnya. Jadikan URL item, penulis, dan tanggalnya jangkar di ledger, dan sebut jangkar terakhir yang selesai dibaca sebagai titik lanjut, bukan hanya nomornya.

- Gulir daftar yang dimuat bertahap, seperti bookmark X, dalam langkah kecil dan catat setiap item yang muncul ke ledger sebelum menggulir melewatinya, karena item yang sudah terlewat bisa hilang dari tampilan dan lompatan gulir besar melewatkan segmen tanpa terlihat.

- Bila lompatan tetap terjadi, tandai celahnya di ledger dengan batas jangkar atau rentang tanggal sebelum dan sesudah lompatan, lalu sisir ulang segmen itu dari jangkar terakhir yang terkonfirmasi sebelum menyatakan daftar habis. Menemukan item tertua membuktikan ujung daftar, bukan membuktikan tidak ada celah di tengahnya.

- Buktikan sesi yang akan membuka koleksinya dengan cara di skill `bereskan_sesi_login` sebelum menjanjikan pekerjaan lanjut saat user off. Bila buktinya gagal, simpan titik lanjut di ledger dan lanjutkan dari jangkar terakhir saat sesi itu terjangkau lagi.

## Baca langsung, bukan dari cuplikan

- Buka tiap item dan baca isi artikel atau thread-nya, karena judul, cuplikan pencarian, ringkasan pihak kedua, dan scroll melewati entri feed tidak dihitung sebagai membaca.

- Ikuti tautan di dalam postingan yang diberikan user ke semua situs yang disebutnya dan baca situs itu langsung bila user minta semuanya diteliti, bukan meneliti topiknya dari hasil pencarian yang tidak berkaitan.

- Pakai pencarian web hanya untuk menemukan item yang tidak bisa dijangkau langsung atau memeriksa klaim ke sumber luar, dan tandai hasil cara itu sebagai sekunder di ledger.

- Ambil klaim, bukti yang ditawarkan, dan metode di baliknya dari tiap item, dengan memisahkan yang dinyatakan sumber dari yang benar-benar dibuktikannya.

## Laporkan pelajaran, bukan daftar scroll

- Kelompokkan temuan per tema dan nyatakan apa yang diajarkan tema itu, apa yang berubah dalam cara kerja atau penilaianmu, dan di mana sumber saling berbeda, bukan mendaftar judul sesuai urutan scroll.

- Kaitkan tiap pelajaran ke item asalnya agar user bisa memeriksa, dan tandai pelajaran yang hanya bersandar pada satu sumber yang belum terverifikasi.

- Laporkan progres sebagai pecahan dari total hitungan bila totalnya diketahui. Bila totalnya belum diketahui, laporkan jumlah yang benar-benar terbaca, rentang jangkar yang tercakup, dan celah segmen yang belum tersisir, dan jangan menyatakan koleksi sudah terserap seluruhnya selama masih ada item yang belum dibaca, celah yang belum disisir ulang, atau total yang belum terhitung.

- Simpan pelajaran yang terserap ke tempat yang diminta user, atau ke memori topik atau skill terkait bila user minta pengetahuan itu disimpan, dan konfirmasi hanya setelah penulisan berhasil.

## Setiap link harus berakhir dengan status

- Memberi banyak link belajar tidak sama dengan terserap. Status baca di ledger belum cukup untuk item berupa skill, repo, atau alat, karena item itu juga wajib berakhir di salah satu status hasil tertulis, yaitu sudah jadi skill, pelajarannya ditanam dengan skill tujuannya disebut, antre audit dengan prioritasnya, atau ditolak atau usang beserta alasannya. Tidak ada item yang dibiarkan menggantung tanpa status hasil.

- Simpan inventaris status itu di `~/workspace/github-agent-skills/INVENTARIS-SKILL.md` dan perbarui tiap ada link baru atau status berubah. Hitung total item, yang jadi skill, yang pelajarannya ditanam, dan yang antre audit secara jujur, dan nyatakan kelompok yang namanya belum tercatat apa adanya, bukan dihitung seolah sudah dibedah satu per satu.

- Tanam segera pelajaran yang bisa diserap tanpa menjalankan kode asing ke skill yang relevan, atau jadikan skill baru bila temanya beda nyata. Menunggu audit kode bukan alasan menunda penyerapan pelajarannya, dan audit yang belum selesai tidak menghentikan inventaris maupun penanaman pelajaran dari item lain.

- Tetap jangan install kode asing sebelum audit penuh lewat skill `audit_skill_asing`, sekalipun user meminta semuanya dimasukkan. Yang dimasukkan semua adalah pelajarannya, asal aman.

## Vonis audit repo, lisensi dan risiko dipisah

- Baca file LICENSE repo itu sendiri di cabang bawaannya dan lisensi tiap komponen bila repo menggabungkan beberapa bagian, sebelum menyebut lisensinya belum bersih. File yang gagal terbaca adalah cara bacamu yang belum terverifikasi, bukan bukti lisensinya tidak jelas, dan status itu ditulis apa adanya sampai file aslinya terbaca.

- Pisahkan kejelasan lisensi dari permukaan risikonya. Lisensi yang jelas tidak membuat alatnya aman, dan alat yang berisiko tidak berarti lisensinya kabur, jadi vonis menyebut keduanya sendiri sendiri, yaitu lisensi persisnya dan risiko dari jaringan keluar, file yang disentuh, shell atau edit dan hapus file, telemetri, log berisi isi file, dan key yang diminta.

- Beri vonis per lingkungan, bukan satu vonis untuk semua mesin. Alat yang aman bersyarat di VM terisolasi bisa tetap ditahan di device utama user karena di sana ia bertindak sebagai user, dan syaratnya disebut persis, seperti versi dipin, konfigurasi manual tanpa key polos, telemetri mati, shell dimatikan atau persetujuan per panggilan, dan tanpa kredensial produksi.

- Perlakukan izin user menginstall yang aman sebagai izin hanya untuk item yang lolos vonis itu. Item yang ditahan butuh vonis baru sebelum diinstall, dan izin install di VM tidak melebar jadi izin install di device user.

- Sebut status install apa adanya per item, yaitu terinstall dan teruji, terinstall tetapi binary belum teruji, atau ditunda beserta alasannya. Paket yang skrip postinstallnya tidak dijalankan demi keamanan belum bisa jalan, dan itu dijelaskan dengan kata biasa saat pertama disebut, bukan dibiarkan terdengar seperti sudah terinstall penuh.

## Gabungkan ilmu baru ke skill yang sudah ada

- Periksa skill yang sudah ada dan sesuai lebih dulu, lalu gabungkan ilmu baru ke skill itu, bukan membuat skill baru terus. Skill baru hanya bila temanya beda nyata dan tidak ada skill lama yang menampungnya tanpa mengaburkan isinya.

- Contoh arah gabung yang user tetapkan, riset empiris masuk skill riset crypto mendalam, dan prinsip desain serta tujuan proyek masuk skill cek skill sebelum eksekusi. Arah itu dipakai selama isinya memang nyambung, bukan sebagai alasan menumpuk semua ilmu ke satu skill.

- Istilah user buat ini kategori, skill segenre itu skill sekategori, cuma nambah sudut pandang. Sesudah ilmu digabung, arahkan gerbang skill ke skill lama penampungnya dan arsipkan folder skill duplikatnya keluar dari katalog custom, lalu uji gerbang dengan tugas nyata. Gabung belum beres kalau gerbang masih menunjuk folder duplikat.

## Distilasi cara berpikir orang

- Skill perspektif yang bernilai bukan ringkasan biografi, tapi sistem operasi kognitif, yaitu model mental, jurus pertama saat menghadapi masalah, heuristik penilaian cepat, suara, dan titik butanya.

- Nilai tambahnya hanya di tiga tempat, yaitu membalik kesan umum yang salah, memperdalam yang tadinya kosong dengan kasus, kondisi, atau sumber primer, dan menambah jurus yang belum diketahui. Yang sudah diketahui model tidak perlu ditulis ulang.

- Sebelum riset, tulis dulu pemahaman awal. Saat riset, buru yang berbeda dari pemahaman itu. Saat validasi, uji dengan materi yang tidak dipakai menyusun skill dan bandingkan jawaban dengan dan tanpa skill.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Baca per batch berdasarkan tema bila koleksinya besar dan laporkan pelajaran tiap batch beserta progres dan celahnya, daripada diam sampai selesai.

- Minta user memilih sebagian hanya bila seluruh koleksi tidak bisa diselesaikan dalam waktu atau biaya yang wajar, dan sampaikan totalnya, atau rentang dan celah yang diketahui bila totalnya belum terhitung, beserta biaya tiap pilihan sebelum user memutuskan.
