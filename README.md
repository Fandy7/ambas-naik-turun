# BYBIT Naik Turun

Game trading demo simpel: grafiknya ngikut harga asli Bybit secara live, tahan tombol **NAIK** atau **TURUN** buat ikut arah harga, lepas buat cash out.

## Cara main

- Modal demo $1.000, 20 ronde per sesi — tanpa login, wallet, atau uang asli.
- Pilih koin: FARTCOIN, PUMP, PEPE, TAO, ZEC, SUI, DOGE, XRP, SOL, ETH, BTC.
- Pilih bet $50 / $100 / $250 / $500, leverage game 100x / 500x / 1000x, dan auto cash-out (Mati / 1,5x / 2x / 3x / 5x / 10x).
- Tahan **NAIK** kalau yakin harga naik, tahan **TURUN** kalau yakin turun. Multiplier bergerak ngikut harga asli; lepas tombol buat cash out, atau geser buat kunci posisi.
- PnL demo diperbesar dari gerakan harga asli pakai leverage game, biar ronde singkat tetap seru. Harganya asli, skornya demo.

## Jalankan

Buka `index.html` di browser, atau main lewat GitHub Pages repo ini.

Harga live diambil dari API publik Bybit (WebSocket `stream.bybit.com`), tanpa API key. Kalau koneksi harga gagal, game jatuh ke mode **SIMULASI** yang dilabeli jelas.

Dibuat oleh [@0xfandy](https://x.com/404Fandy).
