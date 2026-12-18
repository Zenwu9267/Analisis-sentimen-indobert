# Analisis Sentimen Berbasis Aspek pada Media Sosial X (LDA + IndoBERT)

Tugas akhir S1 Informatika, Universitas Janabadra.
Proyek ini menganalisis tanggapan publik di X (Twitter) terhadap Kementerian Keuangan: **topik apa yang dibicarakan** (aspek), lalu **bagaimana sentimennya** (positif, negatif, netral) pada tiap aspek.

## Alur singkat

1. **Pengumpulan data.** Tweet berbahasa Indonesia dikumpulkan dengan kata kunci terkait Kementerian Keuangan.
2. **Praproses teks.** Pembersihan teks, normalisasi kata tidak baku, penghapusan stopword, dan stemming (Sastrawi). Duplikat dihapus sehingga tersisa 18.241 tweet.
3. **Penentuan aspek dengan LDA.** Jumlah topik dipilih dengan skor koherensi, menghasilkan lima aspek: APBN, Kebijakan Fiskal, Stabilitas Makro, Pajak, serta Tata Kelola & Transparansi.
4. **Pelabelan sentimen.** 4.000 tweet dilabeli manual. Sisanya dilabeli otomatis dengan TF-IDF + Logistic Regression, lalu digabung.
5. **Fine-tuning IndoBERT** untuk klasifikasi sentimen per aspek, diuji pada tiga rasio data (80:20, 70:30, 60:40).

## Isi repositori

| Notebook | Isi |
|---|---|
| `notebooks/01_crawling_data.ipynb` | Percobaan pengumpulan tweet dan analisis awal |
| `notebooks/02_preprocessing_lda_pelabelan_training.ipynb` | Praproses, LDA, pelabelan sentimen, pembagian data, dan training |
| `notebooks/03_evaluasi_model_indobert.ipynb` | Training dan evaluasi IndoBERT (akurasi, F1, matriks konfusi) serta visualisasi hasil |

## Konfigurasi model

| Parameter | Nilai |
|---|---|
| Model dasar | `indobenchmark/indobert-base-p1` |
| Panjang maksimum | 128 token |
| Batch size | 16 |
| Learning rate | 2e-5 |
| Epoch | 8 (pada notebook ini) |
| Rasio data | 80:20, 70:30, 60:40 |

## Hasil pada notebook 03

Hasil pada data uji (angka dari laporan klasifikasi di notebook):

| Rasio | Akurasi | Macro F1 |
|---|---|---|
| 80:20 | 0,81 | 0,73 |
| 70:30 | 0,81 | 0,73 |
| 60:40 | 0,79 | 0,70 |

Angka pada skripsi berasal dari proses training dengan 6 epoch, sehingga bisa berbeda tipis dari angka notebook ini. Rincian lengkap ada di skripsi.

**Catatan keterbatasan:** hanya 4.000 dari 18.241 tweet yang dilabeli manual, sisanya dilabeli model. Karena data uji juga memuat label otomatis, angka akurasi belum sepenuhnya mencerminkan performa terhadap label manusia. Kelas netral paling sulit dikenali.

## Cara menjalankan

Notebook dibuat di **Google Colab** dan membaca data dari Google Drive (`/content/drive/MyDrive/Skripsi/...`).

1. Siapkan dataset tweet sendiri (kolom teks tweet) dan simpan di Google Drive. Data tidak disertakan di repositori ini.
2. Sesuaikan lokasi berkas pada sel yang membaca data.
3. Instal kebutuhan: `pip install -r requirements.txt`
4. Jalankan notebook berurutan dari 01 sampai 03. Untuk training disarankan memakai GPU.

Pada notebook 01, isi `twitter_auth_token` dengan token akunmu sendiri. **Jangan menyimpan token asli di GitHub.**

## Tentang data

Dataset tweet (mentah maupun hasil olahan) **tidak diunggah** demi privasi pengguna dan kepatuhan pada ketentuan X. Nama pengguna dan tautan tweet pada keluaran notebook sudah disamarkan.

## Teknologi

Python, PyTorch, Hugging Face Transformers, scikit-learn, gensim, pyLDAvis, Sastrawi, pandas, matplotlib.

## Penulis

Alif Nafiantoro, Informatika, Universitas Janabadra.
