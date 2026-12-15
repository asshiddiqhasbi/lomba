# Persiapan Lomba — Data Science ARA 8.0 (ITS)

Repository pribadi untuk persiapan dan latihan kompetisi **Data Science ARA 8.0** (Departemen Teknologi Informasi ITS).

> **Catatan Aturan:** Repository GitHub wajib diatur **Private** selama kompetisi berlangsung (lihat [guidebook-data-science-ara-8-0.md](guidebook-data-science-ara-8-0.md)).

---

## Ringkasan Kompetisi (ARA 8.0)

- **Babak Penyisihan:** 4 – 11 Januari 2027 (Online via **Kaggle Competition**)
  - Maksimal **5 submission/hari** (3 submission dipertimbangkan untuk *private score*; *public score* 30% data uji).
  - **Penilaian Penyisihan:**
    - **60% Skor Kaggle** (15% Publik + 45% Privat)
    - **40% Notebook Source Code** (15% Visualisasi & Pemahaman Data, 15% Teknik Analisa & Processing, 10% Model Development)
  - **Aturan Penting:**
    - Notebook wajib *reproducible* (pakai *random seed*, jalan tanpa error, tanpa *hardcoding*).
    - Dilarang menggunakan AutoML, LLM, atau GenAI untuk melakukan prediksi/mengolah dataset langsung (GenAI hanya boleh untuk bantu belajar/menulis kode).
    - Repo GitHub wajib **Private**.
- **Babak Final:** 23 Januari 2027 (Offline di ITS Surabaya; pengumuman finalis 15 Jan, TM 17 Jan)
  - Presentasi slide **PDF** (10 menit paparan + 20 menit tanya jawab).
  - **Penilaian Final:** Kejelasan & Alur Penyampaian (35%), Tanya Jawab (30%), Metodologi & Inovasi (20%), Analisis & Pemahaman Data (15%).

---

## Struktur Folder

- `guidebook-data-science-ara-8-0.md` — Ringkasan lengkap guidebook lomba ARA 8.0.
- `latihan-spaceship-titanic/` — Simulasi latihan pertama menggunakan dataset Kaggle *Spaceship Titanic*.
  - `notebook.ipynb` — Notebook EDA, visualisasi, preprocessing, dan model baseline.

---

## Progres Latihan: Spaceship Titanic

- **Status:** Baseline selesai & sudah dicoba *submit* ke Kaggle.
- **Model Baseline:** `RandomForestClassifier` (200 trees, `random_state=42`) dengan `SimpleImputer` + `OneHotEncoder` (5-fold `StratifiedKFold`).
- **Skor:**
  - **CV Accuracy Lokal:** `0.7847` (+/- `0.0043`)
  - **Kaggle Public Score:** `0.78653`
- **Rencana Berikutnya:**
  - *Feature Engineering* (`Cabin` -> Deck/Num/Side, `PassengerId` -> Group Size, `TotalSpend`) + coba model lebih kuat, atau bedah & pelajari alur kode yang sudah dibuat.

---

## Cara Setup di Perangkat Lain

1. **Clone repository:**
   ```powershell
   git clone https://github.com/asshiddiqhasbi/lomba.git
   cd lomba\latihan-spaceship-titanic
   ```
2. **Buat & aktifkan virtual environment (`.venv`):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. **Install library yang dibutuhkan:**
   ```powershell
   pip install --no-cache-dir pandas numpy scikit-learn jupyter ipykernel
   pip install --no-cache-dir --only-binary :all: matplotlib seaborn
   ```
4. **Siapkan dataset:**
   - Download `spaceship-titanic.zip` dari [Kaggle Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic/data).
   - Ekstrak `train.csv`, `test.csv`, dan `sample_submission.csv` ke dalam folder `latihan-spaceship-titanic/data/`.
5. **Buka `notebook.ipynb`** dan pilih kernel `.venv`.
