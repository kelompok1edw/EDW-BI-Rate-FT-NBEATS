# Sumber dan batasan data

Snapshot: nilai persis dari variabel SNAPSHOT_CSV yang tertanam pada notebook, 202 bulan dari Januari 2010 sampai Oktober 2026. CSV adalah salinan data analisis kelompok, bukan unduhan baru. Tanggal unduh sumber individual belum dicatat; verifikasi dengan pengelola data kelompok.

- BI Rate 2016–2026: https://www.bi.go.id/id/statistik/indikator/bi-rate.aspx
- BI Rate 2005–2015: https://databoks.katadata.co.id/moneter/statistik/aa294b3e54a21d5/bi-rate-2005-2015
- Harga emas: https://www.in2013dollars.com/gold-price — menurut laman, sejak Agustus 2000 berupa harga penutupan futures GC CME dalam USD per troy ounce (bukan harga ritel emas Indonesia).
- Kurs: https://fred.stlouisfed.org/series/CCUSMA02IDM618N — OECD via FRED; rata-rata kurs harian bulanan, rupiah per dolar AS.
- Pergantian instrumen: https://www.bi.go.id/en/publikasi/laporan/pages/monetary-policy-report-quarter-ii-2016.aspx — instrumen baru efektif 19 Agustus 2016.
- Verifikasi tahun 2011: https://www.bi.go.id/id/publikasi/laporan/Documents/774530cf2a18418cacd63e10d9e498f2LKTBI2011.pdf — BI Rate 6,50% pada Januari, 6,75% pada Februari–September, 6,50% pada Oktober, dan 6,00% pada November–Desember. Snapshot utama tidak dikoreksi diam-diam; notebook menjalankan skenario koreksi tahun 2011 sebagai uji sensitivitas.

| Kolom | Definisi | Unit |
|---|---|---|
| Bulan | Awal bulan (label kalender) | YYYY-MM-DD |
| rate | Level suku bunga kebijakan pada snapshot kelompok | persen |
| gold_usd | Harga emas global | USD/troy ounce |
| fx | Kurs rupiah terhadap USD | IDR/USD |

Proxy emas rupiah per gram dihitung di notebook: gold_usd × fx / 31.1034768. Model menggunakan Δ BI Rate dan return log harga emas dengan ketersediaan input tertunda satu bulan.

**Catatan penting:** sumber data dapat memiliki ketentuan penggunaan dan redistribusi masing-masing. Tinjau izin sebelum merilis CSV dan notebook secara publik (CSV juga tertanam di notebook). Jangan sertakan dokumen Word bersama, materi dosen atau paper pihak ketiga di repositori tanpa hak distribusi. Lakukan audit seluruh data BI Rate bulanan dan waktu rilis, bukan hanya koreksi 2011. Snapshot dipertahankan agar hasil awal dapat ditelusuri.
