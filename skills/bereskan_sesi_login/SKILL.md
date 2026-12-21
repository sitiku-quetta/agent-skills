# Bereskan Sesi dan Login Sendiri

## Tentukan sesi mana yang mengerjakan, sebelum mulai

- Tentukan dulu sesi mana yang akan mengerjakan tugasnya, yaitu browser user yang sudah login, browsermu sendiri, atau CLI di mesinmu, karena ketiganya sesi yang berbeda dan login di satu tempat tidak membuktikan login di tempat lain.

- Bila user bilang ia sudah daftar atau sudah login, atau menyuruh memakai browsernya, mulai dari sesi itu dan jangan membuka kartu login baru di browsermu. Periksa dulu di sesi tersebut apakah akunnya terbaca, misalnya nama akun, saldo kredit, atau halaman akunnya, sebelum meminta kredensial apa pun.

- Bawa bahan tugasnya sendiri dari workspace, seperti aset, prompt, dan file referensi yang sudah ada padamu, dan sebutkan daftarnya dalam brief tugas browser. Jangan meminta user mengirim ulang bahan yang sudah kamu pegang.

- Periksa bukti yang sudah tersedia sebelum bertanya ke user soal cara ia mendaftar, misalnya konteks percakapan, memori, atau email pemberitahuan masuk yang memang sudah boleh kamu baca. Pertanyaan yang jawabannya sudah ada di bukti itu membuang giliran user.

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

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Kerjakan bagian tugas yang tidak butuh sesi selagi menunggu langkah user, seperti menyiapkan paket prompt, hitungan biaya, dan daftar bahan, agar satu langkah user langsung membuka jalan sampai hasil.
