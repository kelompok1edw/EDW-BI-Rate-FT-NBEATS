# Peramalan BI Rate dengan Model Hibrida Fungsi Transfer dan N-BEATS

Repositori pendamping penelitian Kelompok 1 EDW, Departemen Statistika ITS.

## Deskripsi

Studi mengevaluasi model C2 (fungsi transfer dasar + koreksi residual N-BEATS) dengan harga emas yang dikonversi ke rupiah per gram, menggunakan data Januari 2010–Oktober 2026. Evaluasi expanding-window rolling origin membandingkan 14 model pada horizon 1, 3, dan 6 bulan. MASE satu bulan merupakan kriteria utama. Dalam hasil tersimpan, C2 belum menunjukkan keunggulan yang konsisten terhadap baseline. Hasil test telah dilihat dalam eksperimen sebelumnya; analisis tambahan bersifat eksploratif.

## Struktur berkas

| File | Keterangan |
|---|---|
| EDW_Kel1_Fair_Tuning_FT_NBEATS.ipynb | Salinan identik notebook yang dilampirkan kelompok, dengan output tersimpan. |
| dataset_snapshot.csv | Snapshot 202 bulan yang diekstrak tanpa perubahan dari SNAPSHOT_CSV di notebook. |
| DATA_SOURCES.md | Sumber data, definisi variabel, koreksi 2011, dan batasan redistribusi. |
| seeds.json | Seed eksperimen utama serta seed uji sensitivitas. |
| environment.txt | Versi perangkat lunak yang tercatat pada output. |
| requirements.txt | Daftar paket; versi paket yang diketahui dicantumkan. |
| AI_USE.md | Pernyataan penggunaan alat AI. |
| SHA256SUMS.txt | Checksum notebook dan snapshot untuk identifikasi versi. |

## Menjalankan analisis

1. Buka notebook memakai Jupyter/IPython atau Google Colab. Pada Colab, unggah berkas .ipynb atau pilih File > Open notebook > GitHub setelah repositori dibuat.
2. Jika paket tidak tersedia, gunakan lingkungan Python yang sesuai dengan environment.txt. requirements.txt mencatat versi paket yang diketahui; periksa ketersediaan dan kompatibilitasnya.
3. Restart kernel, lalu jalankan semua sel sesuai urutan dari awal, dengan FAST=False dan RUN_SENS=True bila akan menghasilkan seluruh keluaran paper. Sel sensitivitas bergantung pada histori eksekusi IPython. RUN_CHRONOS dan RUN_MCS tetap False karena bukan bagian eksperimen utama.
4. Notebook berisi snapshot tertanam; CSV pendamping tidak perlu dimuat terpisah. Output dihasilkan ke output_EDW_FAIR dan folder sensitivitas. Sel terakhir mengekspor hasil inti dalam ZIP. Uji tambahan dapat membutuhkan waktu lebih lama daripada eksperimen utama.

## Desain eksperimen

- Kalibrasi: Jan 2010–Des 2016 (84 bulan), bagian dari development.
- Development: Jan 2010–Okt 2022 (154 bulan).
- Validasi: Nov 2022–Okt 2024 (24 bulan).
- Test: Nov 2024–Okt 2026 (24 bulan).
- Horizon: 1, 3, 6 bulan; jumlah target test masing-masing 24, 22, 19.
- Seed utama: 11, 23, 37; seed sensitivitas: 11, 23, 37, 41, 53, 67, 79, 83, 97, 101.
- MASE memakai rata-rata perubahan absolut satu bulan sebelum test; evaluasi juga memakai RMSE dan MAE.

## Reproduksibilitas dan izin

Notebook tidak diubah dan model tidak dijalankan ulang saat paket ini disiapkan. Lihat output tersimpan untuk hasil eksperimen. Snapshot utama memiliki perbedaan historis 2011; skenario sensitivitas menggunakan koreksi terpisah. Jangan mengganti snapshot tanpa menjalankan ulang dan memperbarui hasil paper. Catat tanggal unduh data asli dan versi lingkungan lengkap ketika diverifikasi.

Mulai dengan repositori Private. Sebelum membuka ke publik, semua anggota perlu menyetujui rilis, memastikan tidak ada data pribadi atau kredensial, dan memeriksa hak redistribusi dari sumber data (termasuk snapshot yang tertanam di notebook). Jika data tidak boleh dibagikan, jangan merilis CSV atau notebook berisi snapshot; sediakan kode pemrosesan dan tautan sumber yang sah sebagai gantinya. Tidak ada lisensi yang diterapkan secara otomatis; tim harus menyepakati lisensi kode/data yang sesuai.

Lihat DATA_SOURCES.md dan AI_USE.md.
