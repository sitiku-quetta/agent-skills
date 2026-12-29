# Bereskan Sesi dan Login Sendiri

## Tentukan sesi mana yang mengerjakan, sebelum mulai

- Tentukan dulu sesi mana yang akan mengerjakan tugasnya, yaitu browser user yang sudah login, browsermu sendiri, atau CLI di mesinmu, karena ketiganya sesi yang berbeda dan login di satu tempat tidak membuktikan login di tempat lain.

- Bila user bilang ia sudah daftar atau sudah login, atau menyuruh memakai browsernya, mulai dari sesi itu dan jangan membuka kartu login baru di browsermu. Periksa dulu di sesi tersebut apakah akunnya terbaca, misalnya nama akun, saldo kredit, atau halaman akunnya, sebelum meminta kredensial apa pun.

- Bawa bahan tugasnya sendiri dari workspace, seperti aset, prompt, dan file referensi yang sudah ada padamu. Jangan meminta user mengirim ulang bahan yang sudah kamu pegang.

- Periksa bukti yang sudah tersedia sebelum bertanya ke user soal cara ia mendaftar, misalnya konteks percakapan, memori, atau email pemberitahuan masuk yang memang sudah boleh kamu baca. Pertanyaan yang jawabannya sudah ada di bukti itu membuang giliran user.

## Periksa jalur kredensial dan bekal tugas sebelum mulai

- Sebelum mengumumkan pekerjaan mulai atau meluncurkan tugasnya, buktikan jalur kredensial yang akan dipakai benar-benar bisa dipakai di lingkungan itu dengan bacaan yang tidak mengubah apa pun. Kata sandi yang tersimpan di brankas aman hanya membuka jalur browser dan tidak bisa diambil jadi teks untuk CLI, jadi jangan merencanakan push atau unggahan CLI di atasnya. Untuk jalur CLI, periksa dulu status login alatnya, remote dan credential helper-nya, serta apakah kunci SSH terdaftar dan jalurnya terjangkau, sebelum mencoba jalur itu selagi user menunggu.

- Bila satu jalur sudah pernah terbukti berhasil untuk layanan itu, misalnya unggahan lewat browser dengan login tersimpan, pakai jalur terbukti itu lebih dulu. Jalur baru yang belum terbukti hanya dicoba bila jalur terbukti gagal atau memang tidak bisa mengerjakan tugasnya, bukan sebagai percobaan pertama yang membuat pekerjaan muter.

- Cocokkan bekal file tugas browser dengan manifest pekerjaannya sebelum meluncurkannya. Hitung dan daftar tiap file yang harus diunggah, termasuk isi tiap folder, lalu berikan file itu satu per satu lewat mekanisme grant tugasnya. Menyebut nama file atau arsip di dalam brief bukan memberikannya, dan tugas browser tidak bisa membaca file workspace yang tidak diberikan kepadanya.

- Periksa cara situs tujuan memperlakukan unggahan sebelum memilih bentuk bekalnya. Unggahan web layanan hosting kode tidak mengekstrak arsip zip menjadi folder, jadi arsip saja menghasilkan file zip di repo, bukan folder isinya. Siapkan sejak awal file hasil ekstrak per folder, atau metode ekstraksi yang memang disetujui user beserta akibatnya seperti commit tambahan dan pemakaian resource layanan, jangan baru memutuskannya setelah tugas berhenti bertanya.

## Key di kotak aman untuk alat lokal

- Periksa dulu apakah key layanan itu sudah user masukkan ke kotak aman atau connector sebelum meminta apa pun ke user. User yang sudah menyerahkan key sekali tidak boleh diminta mengedit file env, mengunggah file berisi key, atau membagikan keynya lagi hanya karena alat lokal butuh key di lingkungannya sendiri.

- Batas tidak bisa diekstrak itu bukan alasan melempar pekerjaan balik ke user. Sebut batasnya singkat, lalu bangun jalannya sendiri.

- Jalan yang terbukti adalah jembatan proxy lokal. Alat lokal menerima token dummy acak dengan izin file ketat, proxy hanya mendengar di 127.0.0.1, memeriksa token dummy itu lalu membuangnya, dan meneruskan permintaan lewat helper connector yang memakai akses kotak aman. Key asli tidak masuk alat lokal, file, environment, log, atau chat.

- Batasi proxy hanya pada path dan metode yang tugas butuhkan, tolak path lain, matikan redirect, dan jangan log body atau header. Matikan proxy dan gateway alatnya sesudah tes selesai, kecuali user menyetujui layanan persisten.

- Bedakan bukti jalur tersambung dari bukti hasil terhasil. Meter atau saldo yang terbaca dan penolakan antrean atau rate limit dari provider membuktikan autentikasi sampai ke provider, tetapi hasil kerja belum ada sampai respons suksesnya benar benar keluar. Batasi percobaan ulang terjadwal dalam jumlah yang user setujui dan hanya bila jalurnya jalan tanpa klik atau kode dari user, berhenti begitu berhasil, dan jangan mengulang rapat saat antrean penuh.

- Ekspor profil atau persona alat lokal adalah urusan terpisah dari kredensial. Buktikan bagian persona, memori, dan skill ikut dalam ekspor tanpa kredensial sebelum menjanjikan alat di mesin lain akan membawa kepribadian yang sama.

## Profil publik bukan berarti akses penuh

- Uji kedalaman bacaan halaman publik sebelum menjanjikan hasilnya, bukan hanya apakah halamannya terbuka. Situs sosial bisa menampilkan bio dan beberapa postingan terbaru tanpa masuk, lalu mengunci daftar lengkapnya di balik login, jadi halaman yang terbuka belum membuktikan postingan yang dibutuhkan bisa dibaca.

- Sebutkan batas itu ke user sejak awal bila kedalamannya belum terbukti, misalnya bacaan tanpa masuk mungkin berhenti di beberapa postingan terbaru. Jangan meyakinkan user bahwa login tidak dibutuhkan hanya karena profilnya publik.

- Jalankan sumber resmi lain secara paralel selagi bacaan profil berjalan, seperti situs dan dokumentasi resmi proyeknya, agar vonis tidak menunggu satu jendela browser yang mungkin terkunci. Batasi tugas browser pada bacaan yang memang hanya ada di sana, dan jangan meluncurkan dua tugas browser panjang untuk dua profil bila keduanya akan menabrak batas login yang sama.

- Periksa keadaan tugas yang sebenarnya sebelum menjawab user yang menanyakan status atau login. Bila tugasnya sudah berhenti menunggu login, kata sandi tersimpan ditolak, atau jendelanya masih nyangkut, katakan keadaan itu apa adanya beserta bukti yang sudah terbaca, bukan bahwa pekerjaan masih berjalan normal.

- Berhenti mengulang login yang kata sandi tersimpannya sudah ditolak situs. Laporkan penolakannya, pakai bukti yang sudah terbaca dan sumber resmi lain untuk menyelesaikan penilaian sebisa mungkin, lalu tawarkan pembaruan login lewat jalur aman hanya bila bacaan yang terkunci memang menentukan vonisnya.

- Tutup jendela dan tab yang sudah tidak dibutuhkan begitu hasilnya cukup untuk dinilai, dan jaga tab aktif seminimal mungkin terutama di browser user. Tab yang menumpuk memboroskan baterai user, dan jendela yang dibiarkan menunggu login membuat pekerjaan terlihat masih berjalan.

## Akun milikmu sendiri bukan pekerjaan user

- Bedakan akun user dari akun yang user suruh kamu buat untuk dirimu sendiri dengan emailmu. Untuk akunmu sendiri, buktikan dulu sesi Google atau login tersimpan di browsermu sendiri dan pakai pilihan Continue with Google dari sesi itu sebelum menampilkan kartu login ke user.

- Ambil kode verifikasi akunmu sendiri dari emailmu lewat jalur terlindungi yang tersedia dan masukkan sendiri. User yang sudah menyuruhmu membuat akunmu sendiri tidak boleh disuruh mengisi kartu, membuka emailmu, atau turun tangan hanya karena sesi browser kerja belum terbaca login.

- Bila kartu nama pengguna dan kata sandi tetap muncul untuk akunmu sendiri padahal situsnya menawarkan Continue with Google atau Sign up with Google dan jalur itulah yang ditugaskan, jangan teruskan kartu itu ke user. Arahkan tugas browsernya kembali mengeklik jalur Google dari sesi tersimpanmu dan menyelesaikan verifikasi akunmu sendiri, karena kartu yang muncul adalah bawaan browser, bukan bukti jalur Google tidak tersedia. Eskalasi hanya bila jalur Google terbukti tidak tersedia atau verifikasinya terkunci untuk user, dan user yang pernah mengisi kartu sekali tidak membuat kartu itu jadi jalur berikutnya.

- Bila sesi di satu jendela browser tidak terbaca, periksa sesi tersimpan dan jendela browsermu yang lain yang memang boleh dipakai sebelum menyimpulkan user harus login. Kartu login yang muncul bukan bukti tidak ada jalanmu sendiri, dan eskalasi ke user mengikuti aturan langkah khusus user di bawah.

## Bereskan hambatannya sendiri dulu

- Kerjakan sendiri semua klik biasa, pengisian formulir yang datanya sudah diberikan, pilihan masuk dengan akun yang sudah tersimpan, dan pengulangan langkah yang gagal karena sesi nyangkut, termasuk menutup tugas yang macet dan memulai ulang bersih di sesi yang benar.

- Periksa sendiri hal yang bisa kamu periksa dari sisimu sebelum menyuruh user memeriksanya, dan bedakan hasil sisimu dari hasil sisi user. Alamat IP browsermu bukan alamat IP user, dan bila IP atau lokasi user tidak terbaca dari sisimu, katakan batas itu setelah kamu benar-benar mengecek, bukan sebagai jawaban pertama.

- Naikkan ke user hanya langkah yang memang hanya ia yang bisa, seperti mengisi kartu kata sandi aman, verifikasi nomor telepon, pembayaran, atau klik persetujuan yang hanya muncul untuknya. Sebutkan langkah persisnya, apa yang sudah kamu coba, dan bahwa pekerjaan lanjut sendiri begitu langkah itu selesai, bukan pertanyaan terbuka yang mengembalikan seluruh tugas ke user.

- Jangan meminta user mengambil alih browser untuk klik yang bisa kamu lakukan sendiri. Pengambilalihan hanya untuk langkah yang memang terkunci untuk user, dan tugasnya lanjut dari titik yang sama setelah ia mengembalikan kendali.

- Hormati batas lingkup yang user tetapkan untuk percobaan itu, seperti satu klip atau kredit gratis saja, dan periksa harga atau biaya langkahnya sebelum menjalankannya di sesi mana pun.

## Buktikan sesinya tersimpan, bukan hanya otorisasinya berhasil

- Perlakukan banner berhasil masuk dan otorisasi yang diterima sebagai langkah tengah, bukan bukti sesi siap dipakai. Buktikan dengan bacaan yang tidak mengubah apa pun di lingkungan yang sama, misalnya memuat ulang halaman akun, membaca saldo kredit, atau menjalankan perintah tes CLI yang hanya membaca status.

- Laporkan tiga keadaan itu terpisah bila hasilnya beda, yaitu alat terpasang, akun terotorisasi, dan sesi aktif tersimpan. Langkah sesudah otorisasi yang timeout, seperti memuat plan atau profil dari server, bisa membuat sesi tidak tersimpan walau loginnya sempat berhasil, dan perintah berikutnya akan tetap meminta masuk.

- Jangan menjanjikan pekerjaan lanjut saat user off sebelum bukti sesi itu lolos di browser atau CLI yang benar-benar akan mengerjakannya. Login yang tersimpan di vault belum membuktikan situs menerimanya dari browsermu.

## Jangan jadwalkan ulang langkah yang menunggu user

- Jadwalkan percobaan ulang tanpa user hanya bila seluruh jalurnya sudah terbukti jalan tanpa klik, kata sandi, kode, atau persetujuan dari user. Percobaan terjadwal yang berhenti menunggu persetujuan hanya membakar waktu sampai timeout dan kodenya kedaluwarsa.

- Bila langkah berikutnya butuh user, berhenti di situ, simpan titik lanjutnya, dan tawarkan percobaan lagi saat user online agar persetujuannya bisa langsung diklik. Jangan memasang retry otomatis berikutnya untuk hambatan yang sama.

## Periksa keadaan sebelum mengulang langkah yang putus

- Bila sesi browser putus atau berpindah di tengah tugas, periksa dulu keadaan akunnya sebelum mengulang, yaitu apakah kredit sudah terpakai, prompt sudah terkirim, file sudah terunggah, atau hasil sudah terbentuk. Mengulang tanpa pemeriksaan bisa membakar kredit atau membuat hasil ganda.

- Laporkan keadaan yang terkonfirmasi apa adanya, termasuk yang belum terjadi, seperti kredit utuh, belum ada yang terunggah, dan tidak ada pembelian. Bedakan yang terkonfirmasi dari yang belum bisa kamu baca karena sesinya sedang tidak terjangkau.

- Lanjutkan dari titik putusnya di sesi yang benar begitu sesi itu terjangkau lagi, dengan bahan yang sama yang sudah kamu bawa, bukan memulai dari nol atau meminta user menyiapkan ulang.

## Akses naik turun dan kerja terjadwal

- Perlakukan satu login yang berhasil sebagai bukti sesaat, bukan bukti akses stabil untuk kerja tanpa user. Situs bisa menerima login sekali lalu menolak browser yang sama dengan 403 pada run berikutnya, jadi sebut aksesnya naik turun sampai beberapa run terjadwal benar benar lolos.

- Jangan menjanjikan user boleh menutup browsernya dan semua jalan otomatis sebelum kestabilan itu terbukti. Janji itu hanya untuk layanan yang sesinya sudah lolos berulang di lingkungan yang mengerjakannya.

- Di tiap run terjadwal, batasi percobaan ulang ke layanan yang menolak dalam jumlah kecil dan selesaikan bagian yang jalurnya terbuka. Laporkan status per layanan beserta angka hasilnya, supaya satu layanan yang kena 403 tidak menghapus hasil layanan lain yang berhasil dan run tidak dilaporkan gagal total.

- Bila penolakan yang sama mencapai tiga run berturut turut atau bertahan sekitar sehari, eskalasi satu kali dengan pola lengkapnya, yaitu sejak kapan, berapa run, bagian mana yang masih menghasilkan beserta angkanya, dan pilihan jalur lain yang sudah dicek seperti OAuth, API resmi, penjadwal pihak ketiga, mengurangi frekuensi cek, atau menghentikan bagian yang terblokir. Sebut biaya dan akibat tiap pilihan, lalu minta keputusan user. Laporan per run sesudahnya tetap singkat bila user memang memesan laporan tiap run, dan eskalasi yang sama tidak diulang tiap jam.

- Bandingkan layanan yang sama antar sesi yang memang boleh dipakai sebelum menyimpulkan akunnya yang dibatasi. Bila layanan terbaca dari sesi lain pada hari yang sama tetapi menolak browser kerja terjadwal, blokirnya spesifik lingkungan, bukan akun. Kontras itu bahan keputusan user, bukan izin memakai sesi lain di luar lingkup yang user tetapkan untuk tugas terjadwalnya.

- Bila bukti satu run tidak sampai atau tidak bisa disertifikasi, laporkan run itu belum terverifikasi dan periksa log serta state runnya sebelum menyebut angka apa pun. Angka run sebelumnya bukan angka run ini.

- Jangan menaikkan frekuensi percobaan login ke situs yang sedang menolak untuk mengejar jadwal. Run berikutnya sesuai jadwal yang user tetapkan adalah batasnya, dan percobaan rapat di dalam satu run bisa memperburuk pembatasan akun.

## Laporkan status sebelum ditanya

- Untuk pekerjaan browser, unduhan, audit, atau install yang berjalan lebih dari beberapa menit, kirim status di tengah sebelum user menanyakannya. Sebut yang sudah selesai, langkah yang sedang jalan, ukuran atau progres yang terbaca, dan hambatan yang sudah ditemui.

- Bedakan proses yang hidup tetapi lambat dari proses yang macet dengan bukti progresnya, misalnya ukuran unduhan yang naik. Bila belum ada bukti progres, katakan itu dan sebut pilihan menunggu atau menghentikannya.

- Jangan menunggu hasil akhir untuk mengakui keterlambatan. Status jujur di tengah lebih berguna daripada laporan lengkap yang datang setelah user menegur lamanya.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Kerjakan bagian tugas yang tidak butuh sesi selagi menunggu langkah user, seperti menyiapkan paket prompt, hitungan biaya, dan daftar bahan, agar satu langkah user langsung membuka jalan sampai hasil.
