# Strategi Trading & Memecoin

Pelajaran dari bookmark X Quetta (jad @bwthyo, Didi @DidiTrading, Minervini, Kiriko @KirikoWeb3, Miyu, dan lain-lain), draf strategi, playbook exit, dan jurnal paper trading. Dokumen kerja: `~/workspace/memecoin-strategy/STRATEGI.md`, `~/workspace/proactivity/memecoin-exit-playbook/EXIT-PLAYBOOK.md`, `~/workspace/proactivity/paper-trading-memecoin/JURNAL-PAPER-TRADING.md`. Baca dokumen itu sebelum memakai angka persisnya.

## Batas yang tidak boleh dilanggar

- Wallet khusus terpisah, bukan wallet utama. Private key tidak pernah diminta, diterima, atau disimpan.
- Strategi dan paper trading dulu (minimal dua minggu) sebelum modal asli. Eksekusi hanya dengan persetujuan Quetta.
- Memecoin adalah spekulasi berisiko tinggi; jangan menjanjikan profit. Berburu token baru acak adalah lotre (graduation pump.fun di bawah ~2%), bukan strategi.

## Entry: sabar di retest, bukan pump pertama

- Jangan kejar pump migrasi/break pertama; tunggu dump lalu retest yang bertahan (jad; EMA20×15m Miyu: entry di retest/touch setelah break).
- Filter tren wajib sebelum masuk (EMA50 4 jam, MACD under-zero cross, Ichimoku dari bookmark): konfirmasi dulu, baru entry. Sinyal false saat sideways.
- Pasang harga, jangan kejar harga: stink bid/limit order sabar di pasar baru berspread lebar mengalahkan market-buy FOMO (Didi, Polymarket).
- Entry bertahap, sizing kecil, keluar bila struktur rusak.

## Sizing ditentukan likuiditas

- Cek likuiditas dan holder sebelum ukuran posisi: FDV besar dengan volume harian kecil = risiko exit besar (contoh $QF di bookmark).
- Cek alokasi insider dan emisi (airdrop/miner/VC/presale) sebelum percaya narasi "fair launch" (contoh $FLOP).
- Patokan dokumen kerja: maks 2% wallet khusus per posisi, posisi maks 2–3% likuiditas pool, satu penjualan maks ~10% volume harian. Batas rugi harian −6%.

## Exit dan cashout

- Take-profit parsial bertahap; uji dua ladder berdampingan di sinyal paper yang sama minimal dua minggu (A: 50% di 2x, 25% di 4x, sisa trailing 30%; B: 40% di +50%, 30% di 2x, sisa trailing 30%, moonbag maks 10–20%). Ladder klasik "jual separuh di 2x" bisa terlalu telat.
- Keluar paksa mengoverride ladder: stop −30%, time stop 4 jam belum +50%, LP/dev/authority bermasalah.
- Cashout: modal awal keluar dari wallet khusus, sapu 50% profit bersih mingguan keluar. Pembanding opportunity cost: deposito 6,5%/tahun dari bookmark.
- Filter anti-rug wajib: mint/freeze authority dicabut, metadata immutable, LP dibakar/dikunci terverifikasi onchain, top-10 holder <30%, riwayat deployer bersih, volume dari banyak wallet unik, tidak ada bundle cluster. Gagal dua = lewati.

## Disiplin dan risiko sistemik

- Fondasinya disiplin risiko dan cut loss, bukan prediksi (Minervini).
- Uji strategi dengan simulasi dan aturan eksplisit dulu sebelum uang asli (Kiriko: bot 4 aturan, 35 sim-trade/46 jam).
- Kemewahan/hype (Rolex Indicator) adalah indikator euforia lagging, tanda fase akhir, bukan sinyal masuk awal.
- AI trading pun kena cascade likuidasi; waspadai likuidasi terarah dan market maker yang melihat flow di CEX.
- Klaim tidak terverifikasi jangan dijadikan aturan: trik VPN/geoblock dan video meme 200x (survivorship bias) dari bookmark ditolak sebagai aturan.
