
📊 Infrastructure Project Monitoring & Early Delay Prediction Pipeline


📌 Latar Belakang Masalah

Dalam pengelolaan puluhan proyek infrastruktur lintas wilayah, pemantauan progres mingguan dan deteksi keterlambatan sering kali dilakukan secara manual melalui pengecekan lembar kerja satu per satu. Proses manual ini memakan waktu lama, rentan terhadap duplikasi maupun data uji coba (dummy data), serta menyulitkan deteksi dini terhadap proyek yang berpotensi melewati batas waktu kontrak.

🎯 Tujuan Proyek

1. Otomasi Data Cleaning: Membersihkan data ekspor mentah secara otomatis dari entri uji coba, proyek yang telah selesai (100%), serta menyeragamkan format tanggal dan metrik persentase.
2. Klasifikasi Status Keterlambatan: Menghitung selisih hari keterlambatan kontrak (overdue) dan deviasi progres (Realisasi - Rencana) untuk memprioritaskan tindak lanjut evaluasi.
3. Analitik Prediktif (Early Warning System): Menghitung laju progres harian (velocity rate) setiap proyek guna memprediksi potensi keterlambatan penyelesaian sebelum tanggal akhir kontrak tiba.

🛠️ Teknologi & Alat yang Digunakan

• Bahasa Pemrograman: Python 3
• Library Data Processing: Pandas, NumPy, Datetime
• Visualisasi Data (BI): Tableau Public
• Environment: Google Colaboratory

📂 Struktur Repositori

• Project_Monitoring_Delay_Prediction.ipynb — Notebook utama berisi skrip data cleaning, feature engineering, dan algoritma prediksi risiko keterlambatan.
• dummy_projects_export.xlsx — Dataset mentah samaran yang digunakan sebagai input simulasi pipeline.
• Hasil_Analisis_Portofolio.xlsx — Dataset bersih hasil olahan yang siap dihubungkan ke Tableau untuk visualisasi KPI dan peta sebaran proyek.

⚙️ Alur Kerja Pipeline (ETL & Analytics)

1. Extract & Cleaning: Memuat data ekspor proyek (dummy_projects_export.xlsx), menghapus entri non-produksi ([Dummy]/Test), dan menyaring proyek aktif (Realisasi < 100%).
2. Feature Engineering:
	• Hari_Terlambat_Kontrak: Selisih antara tanggal evaluasi dengan tanggal selesai kontrak.
	• Deviasi_Hitung: Selisih antara persentase realisasi fisik dan target rencana.
	• Laju_Progres_Harian (%): Rasio capaian realisasi terhadap jumlah hari berjalan.
	• Prediksi_Molor_Hari: Perbandingan antara estimasi sisa hari pengerjaan (Sisa Progres / Laju Harian) dengan sisa waktu kontrak resmi.
3. Output & Visualisasi: Menghasilkan dataset terstruktur (Hasil_Analisis_Portofolio.xlsx) yang diurutkan berdasarkan tingkat urgensi dan siap divisualisasikan di Tableau Public.

🔒 Catatan Privasi Data

Seluruh dataset yang disertakan dalam repositori ini telah melalui proses anonimisasi dan transformasi numerik sehingga tidak merepresentasikan data rahasia perusahaan mana pun.
Author: Zhiandra Alhafizh Muhshi — Data Science Student | Data Analyst & Data Engineer Enthusiast
