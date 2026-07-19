# Liryc (I Miss You) - Terminal Lyric Animation

Program ini menampilkan animasi salju dan lirik lagu langsung di terminal.

## Prasyarat
- Python 3 terinstall
- Terminal Windows (CMD/PowerShell)

Cek versi Python:
```bat
python --version
```

## Cara Menjalankan (otomatis 1 klik)
1. Double-click file `run.bat`
   - atau jalankan dari CMD:

```bat
run.bat
```

> Jika `python` tidak dikenali, pastikan Python sudah masuk ke PATH (atau ganti di `run.bat` menjadi path python kamu).

## Cara Mengubah Lirik
Edit file `app.py` pada bagian `LYRICS`:
```py
LYRICS = [
    ("lirik baris 1", durasi_detik),
    ("lirik baris 2", durasi_detik),
]
```
Durasi dalam detik. Contoh:
- `( "Merry Christmas, I miss you", 5 )`

## Catatan
- Ukuran tampilan mengikuti nilai `WIDTH=70` dan `HEIGHT=22`.
- Jika layar/terminal terlalu kecil, tampilan bisa terpotong.

---
Selamat menikmati animasinya. ✨

