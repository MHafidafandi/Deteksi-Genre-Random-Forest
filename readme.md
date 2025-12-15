# 🎵 Music Genre Classification using Random Forest (From Scratch)

Project ini merupakan implementasi **klasifikasi genre musik**
menggunakan dataset **GTZAN** dengan pendekatan **ekstraksi fitur audio**
dan **Random Forest yang diimplementasikan dari nol (from scratch)**.

Seluruh proses dikembangkan dan didokumentasikan menggunakan
Google Colab dalam bentuk notebook interaktif.

---

## 📌 Fitur Utama
- Ekstraksi fitur audio (MFCC, Chroma, Spectral Contrast, Tempo, Pitch)
- Segmentasi audio untuk meningkatkan representasi data
- Implementasi Random Forest tanpa library ML siap pakai
- Evaluasi model menggunakan berbagai metrik
- Prediksi genre untuk satu lagu penuh
- Model dan preprocessor dapat disimpan & digunakan kembali

---

## 📂 Struktur Repository
.
├── Deteksi_Genre_Random_Forest.ipynb
├── README.md
├── gtzan_features_mfcc_chroma_contrast_f0.csv
├── genre_classifier_rf.pkl
├── scaler.pkl
├── label_encoder.pkl


---

## 📊 Dataset
Dataset yang digunakan adalah:

**GTZAN Music Genre Classification Dataset**

Dataset terdiri dari 10 genre musik:
- blues
- classical
- country
- disco
- hiphop
- jazz
- metal
- pop
- reggae
- rock

Setiap genre berisi file audio berformat `.wav`.

Dataset diunduh langsung dari Kaggle menggunakan `kagglehub`.

---

## ⚙️ Environment & Dependency

Project ini menggunakan **Python 3.x** dengan library berikut:

numpy
pandas
librosa
matplotlib
seaborn
scikit-learn
joblib
kagglehub


Instalasi dependency (jika diperlukan):
```bash
pip install numpy pandas librosa matplotlib seaborn scikit-learn joblib kagglehub
```

## 🚀 Cara Menjalankan Project
### 1️⃣ Buka Notebook

Upload notebook.ipynb ke Google Colab atau Jalankan secara lokal menggunakan Jupyter Notebook

### 2️⃣ Jalankan Notebook Secara Berurutan

Pastikan menjalankan cell dari atas ke bawah:

- Download dataset
- Load dan eksplorasi data
- Ekstraksi fitur audio
- Pembuatan dataset
- Training Random Forest
- Evaluasi model
- Penyimpanan model
- Prediksi genre lagu baru

### 3️⃣ Training Model
Model Random Forest dilatih menggunakan:
- Bootstrap sampling
- Decision Tree dari nol
- Majority voting untuk prediksi akhir

Evaluasi dilakukan menggunakan:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Cross-validation

### 4️⃣ Prediksi Genre Lagu Baru

Gunakan fungsi berikut:

```bash
predicted_genre = classify_genre_full_song("path/to/audio.wav")
print("Prediksi genre:", predicted_genre)
```
Model akan:
- Membagi lagu menjadi beberapa segmen
- Memprediksi genre per segmen
- Menentukan genre akhir dengan majority voting

### 📈 Hasil Evaluasi

Model mampu mengklasifikasikan genre musik berdasarkan karakteristik audio
dengan performa yang baik, meskipun diimplementasikan tanpa
library Random Forest siap pakai.

Pendekatan ini cocok untuk:
- Pembelajaran algoritma ensemble
- Analisis machine learning berbasis audio
- Eksperimen Music Information Retrieval (MIR)