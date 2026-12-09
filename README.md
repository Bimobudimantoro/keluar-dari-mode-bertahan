# Keluar dari Mode Bertahan — Kalkulator Keuangan Gaji Kecil

> **Gaji kecil pun bisa punya rencana.**
> Kalkulator keuangan Bahasa Indonesia untuk pekerja gaji kecil — bagi gaji 70/20/10, cek cicilan, siapkan dana tahunan, tahan belanja impulsif 48 jam, dan tes butuh vs pengin. Tanpa daftar, tanpa login, gratis, langsung jalan di HP.

Dibangun untuk **Merry Shipmas 2026** (NERDCONF, Open build) — 12–19 Desember 2026.
Seri video keuangan 30 hari "keluar dari mode bertahan" oleh Bimo Budimantoro.

**Coba langsung:** buka `index.html` di browser, atau lewat GitHub Pages setelah diaktifkan:
`https://bimobudimantoro.github.io/keluar-dari-mode-bertahan/`

![Tampilan mobile aplikasi](screenshot-mobile.png)
*Tampilan di HP (390px) — hero, chip, navigasi, dan kartu Bagi Gaji.*

![Tampilan penuh aplikasi](screenshot-full.png)
*Tampilan penuh — kelima alat + kartu Ringkasan bulan ini.*

## Tampilan Aplikasi

Aplikasi satu halaman, kolom tunggal terpusat (lebar maks 760px), ramah HP — tidak ada scroll horizontal di layar 390px, target sentuh minimal 44px.

- **Warna:** latar hijau-mint pucat `#eef4f1`, kartu putih membulat, teks hampir hitam `#13211c`. Warna merek hijau zamrud `#0b6b4f`, aksen teal `#0e7c86` dan oranye `#d97706` untuk bar pembagian 70/20/10. Font Plus Jakarta Sans.
- **Hero:** pill mint "Seri Keuangan · Keluar dari Mode Bertahan", judul besar "Gaji kecil pun bisa **punya rencana.**", paragraf intro, dan 4 chip putih: ✓ Tanpa daftar, ✓ Bahasa sederhana, ✓ Hitungan otomatis, ✓ Gratis.
- **Navigasi sticky:** 5 pill putih — 1 · Bagi Gaji, 2 · Cek Cicilan, 3 · Dana Tahunan, 4 · Tahan 48 Jam, 5 · Tes Beli. Di HP membungkus jadi 2 baris.
- **Penutup:** kartu gelap "Ringkasan bulan ini" — Gaji bulanan, Tabungan 20%, Sisihan dana tahunan / bulan, Total cicilan, dan Batas cicilan aman.

Tidak ada foto atau ilustrasi — desain sepenuhnya tipografi, bar warna, pill, dan form. Tersedia juga palet dark mode di CSS.

## Fitur — 5 Alat dalam Satu Halaman

| # | Alat | Isinya |
|---|------|--------|
| 1 | **Bagi Gaji 70 / 20 / 10** | Input gaji (contoh: 3.000.000), chip cepat Rp2 / 3 / 4 / 5 juta. Bar pembagian hijau tua 70% / teal 20% / oranye 10%. Tiga baris: Kebutuhan hidup 70%, Tabungan & dana darurat 20%, Senang-senang 10%, lengkap dengan rincian per hari. Contoh: gaji Rp3.000.000 → 70% Rp2.100.000 (Rp70.000/hari), 20% Rp600.000. |
| 2 | **Cek Cicilan & Paylater** | 4 tile statistik: Batas aman ⅓ gaji, Total cicilan, Porsi dari gaji, Sisa ruang cicilan. Meter pemakaian, daftar cicilan yang bisa ditambah / dihapus. Contoh bawaan: "Paylater belanja" dan "Cicilan HP". Kalau total cicilan lewat ⅓ gaji, meter merah penuh dan muncul peringatan "Bahaya". Contoh: cicilan Rp1.500.000 dari gaji Rp3.000.000 = 50%, sudah lewat batas Rp1.000.000. |
| 3 | **Dana Tahunan (Sinking Fund)** | Daftar kebutuhan tahunan multi-pos. Contoh bawaan: Lebaran & THR keluarga Rp3.000.000 (Rp250.000/bln), Pajak & servis kendaraan Rp1.500.000 (Rp125.000/bln), Sekolah anak & lainnya Rp1.500.000 (Rp125.000/bln). Total kebutuhan setahun **Rp6.000.000**, yang harus disisihkan **Rp500.000 / bulan**. Bisa pilih target 6 / 10 / 12 bulan. |
| 4 | **Aturan Tahan 48 Jam** | Input nama + harga barang keinginan, tombol "+ Masukkan ke daftar tunggu", tiap item ada hitung mundur sisa waktu dan bisa dicentang / dihapus. Contoh: "Sepatu baru Rp450.000 · ditambahkan 5 jam lalu" dengan pill amber "Sisa waktu tahan: 43 jam 0 menit". |
| 5 | **Tes 3 Pertanyaan: Butuh atau Pengin?** | Input barang, lalu jawab 3 pertanyaan dengan tombol Ya / Tidak. Vonis otomatis: Cenderung BUTUH, tahan 48 jam, atau Pengin. Ada tombol "Ulangi tes". |

## Cara Pakai

1. Buka `index.html` di browser HP / laptop — tidak perlu install, tidak perlu server.
2. Masukkan gaji bulanan di **Bagi Gaji**, lihat langsung pembagian 70/20/10.
3. Masukkan semua cicilan / paylater di **Cek Cicilan**, pastikan totalnya di bawah ⅓ gaji.
4. Masukkan kebutuhan tahunan di **Dana Tahunan**, lihat sisihan per bulannya.
5. Kalau mau beli sesuatu yang bukan kebutuhan, masukkan dulu ke **Tahan 48 Jam**.
6. Masih ragu? Jalankan **Tes Butuh vs Pengin**.

Semua hitungan otomatis, langsung berubah saat angka diubah.

## Teknologi

- Satu file `index.html` — HTML + CSS + JavaScript, tanpa backend, tanpa database.
- Tanpa login, tanpa akun, tanpa pelacakan.
- Mobile-first, single column, max-width 760px.

Catatan: daftar tunggu 48 jam tersimpan selama halaman terbuka (versi statis, tanpa server).

## Merry Shipmas 2026

- **Event:** Merry Shipmas · Online, NERDCONF, 12–19 Desember 2026
- **Challenge:** Open build
- **Tim:** Solo — Bimo Budimantoro (Founder, @Bimobudimantoro)
- **Repo ini:** dokumentasi dan koleksi project hackathon
- **Live app:** file `index.html` di repo ini (juga tersedia sebagai artifact Muse)

Dibangun oleh Jono untuk Bimo Budimantoro — seri video keuangan 30 hari "keluar dari mode bertahan" di Facebook (Bimo Budimantoro).
