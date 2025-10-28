# SentimenAnalysisMachineLearningProject

Proyek ini berisi pipeline end-to-end untuk membangun model klasifikasi sentimen berbasis teks Reddit terkait isu PSE vs ISR. Seluruh alur dibangun dan didokumentasikan di notebook `combined_sentiment_pipeline.ipynb`, dengan artefak, dataset turunan, serta laporan diekspor ke dalam struktur direktori khusus.

---

## Struktur Proyek
- `combined_sentiment_pipeline.ipynb` – notebook utama yang menjalankan seluruh tahapan (windowing data, preprocessing, labeling, training model, inferensi, hingga pelaporan).
- `reddit_opinion_PSE_ISR.csv` – dataset mentah (ukuran besar) yang di-stream secara bertahap.
- `outputs/`
  - `data_window/` – subset CSV hasil filter jendela tanggal (2024 & 2025).
  - `preprocessed/` – data bersih pasca normalisasi teks.
  - `labeled/` – data yang sudah diberikan label sentimen otomatis (TextBlob).
  - `inference/` – prediksi model untuk data 2025 beserta agregasi time series.
    - `timeseries/` – ringkasan hitung dan proporsi sentimen per periode.
- `artefacts_2024_window_full/` – model terbaik, hasil tuning, dan metadata lainnya.
  - `lexicons/` – cache kamus slang/emoji yang dipakai saat prapemrosesan.
  - `baselines/` – model baseline sebelum tuning hyperparameter.
- `reports_2024_window_full/` – laporan ringkas (Excel) hasil tuning & evaluasi.

> Direktori tambahan akan dibuat otomatis saat notebook dijalankan.

---

## Dependensi Utama
- Python ≥ 3.10 dengan paket:
  - `pandas`, `numpy`, `scikit-learn`, `joblib`, `textblob`, `ftfy`, `ekphrasis`, `emoji`, `tqdm`, `openpyxl`.
  - Opsional: `requests`, `matplotlib`, `seaborn` (untuk visual dan unduhan kamus).
- Jupyter Notebook / JupyterLab untuk menjalankan `combined_sentiment_pipeline.ipynb`.

Instalasi cepat:

```bash
pip install pandas numpy scikit-learn joblib textblob ftfy ekphrasis emoji tqdm openpyxl
```

> Beberapa paket (mis. `ekphrasis`) membutuhkan unduhan data tambahan saat pertama kali dipakai.

---

## Tahapan Pipeline
1. **Windowing Data** – membaca `reddit_opinion_PSE_ISR.csv` secara streaming (`chunksize`) dan menulis subset tanggal tertentu ke `outputs/data_window/`.
2. **Preprocessing** – membersihkan teks (normalisasi slang, emoji, url, dsb.) dan menyimpan hasilnya ke `outputs/preprocessed/`.
3. **Labeling Otomatis** – memberi label sentimen awal menggunakan TextBlob dan menyimpan ke `outputs/labeled/`.
4. **Modeling & Tuning** – membangun berbagai pipeline (NB, SVM, LR, Stacking) dengan `RandomizedSearchCV`, menyimpan model ke `artefacts_2024_window_full/`.
5. **Evaluasi & Ringkasan** – menampilkan metrik, menyimpan laporan Excel (`reports_2024_window_full/`), serta mencatat metadata tuning pada `cv_results_2024_window.json`.
6. **Inferensi 2025** – memuat model terbaik, melakukan prediksi batch, dan menghasilkan agregasi time series sentimen (CSV & visual opsional).

Setiap blok di notebook memiliki indikator status `[OK] …` untuk memudahkan pemantauan progres.

> Dataset mentah sangat besar, pastikan ruang disk mencukupi. Gunakan pengaturan `CHUNKSIZE` dan flag `OVERWRITE_*` bila ingin mengulang proses tertentu tanpa menulis ulang seluruhnya.

---

## Catatan tambahan
- **Repeatability**: Setiap tahap memiliki flag `OVERWRITE_*` dan pengecekan eksistensi file agar proses dapat dilanjutkan tanpa menghapus hasil sebelumnya.
- **Caching kamus**: File di `artefacts_2024_window_full/lexicons` otomatis dibuat dari unduhan; hapus bila ingin refresh.
- **Kinerja**: Untuk tuning, jumlah iterasi (`N_ITER`) dan `SAFE_NJOBS` dapat disesuaikan agar lebih cepat namun perhatikan memori.
- **Monitoring**: Notebook menampilkan ringkasan metrik, confusion matrix, serta preview distribusi label untuk pengecekan kualitas.
- **Ekspor model**: Model terbaik disimpan sebagai `.joblib` dan `.pkl` untuk dipakai ulang di pipeline inferensi.

