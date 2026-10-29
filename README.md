# Churn Prediction App

Contoh aplikasi model serving untuk Sesi 14 (Python Programming for AI - Batch 8). Model machine learning (prediksi customer churn) di-deploy jadi dua bentuk:

- **FastAPI** (`main.py`) - REST API dengan endpoint prediksi, otomatis punya dokumentasi interaktif (Swagger UI).
- **Streamlit** (`app.py`) - antarmuka visual sederhana, tanpa perlu menulis HTML/CSS.

Model (`churn_model.pkl`) adalah Decision Tree yang dilatih dari dataset `telco_churn.csv` (Sesi 10), memprediksi apakah seorang pelanggan berpotensi churn (berhenti berlangganan) atau tidak.

## Struktur Folder

```
churn-prediction-app/
├── main.py              # FastAPI - REST API model serving
├── app.py                # Streamlit - antarmuka visual
├── churn_model.pkl        # Model terlatih (Decision Tree + encoder)
├── requirements.txt       # Daftar dependency Python
├── .gitignore
└── README.md
```

## Cara Kerja Tiap File

Kalau kamu terbiasa kerja di 1 file `.ipynb`, project ini mungkin terasa asing karena kodenya terpisah jadi beberapa file. Ini pola umum yang dipakai hampir semua project Python di dunia nyata:

- **`main.py`** - kode FastAPI. Isinya endpoint (alamat) yang bisa diakses lewat HTTP, misalnya `/prediksi-churn`. File ini yang dijalankan `uvicorn` untuk jadi server API yang terus aktif.
- **`app.py`** - kode Streamlit. Isinya UI (form, tombol, grafik) yang tampil di browser. Dijalankan dengan `streamlit run`.
- **`churn_model.pkl`** - bukan kode, ini model ML yang sudah dilatih dan disimpan (`joblib.dump()`). `main.py` dan `app.py` sama-sama membaca file ini untuk prediksi, tanpa perlu latih ulang tiap kali dijalankan.
- **`requirements.txt`** - daftar library yang dibutuhkan beserta versinya, pengganti `!pip install` yang biasa diketik di Colab. Dengan 1 file ini, siapapun bisa `pip install -r requirements.txt` dan mendapat environment yang sama persis.
- **`.gitignore`** - daftar file/folder yang sengaja tidak ikut di-commit ke Git (misalnya `riwayat.db`, isinya data hasil testing, bukan kode).
- **`README.md`** - file ini sendiri: penjelasan project untuk siapapun yang membukanya pertama kali.

Penjelasan lebih lengkap (termasuk kenapa strukturnya beda dari notebook) ada di dokumen `Panduan_Setup_dan_Troubleshooting_Sesi14.docx` bagian A.

## Instalasi

Pastikan Python 3.10 atau 3.11 sudah terpasang (cek dengan `python3 --version` / `python --version`).

> **Penting kalau folder project ini ada di dalam Google Drive, OneDrive, Dropbox, atau folder sync cloud lain:**
> Jangan buat virtual environment (`venv`) di dalam folder yang disinkronisasi cloud. Proses sinkronisasi bisa merusak file binary Python (`.so` di Mac/Linux, `.pyd` di Windows) sehingga muncul error seperti:
> ```
> ImportError: dlopen(...): tried: '...' (section '__DATA/__thread_bss' has a zero-fill section type, but offset field is not zero)
> ```
> Solusinya: buat folder `venv` di **luar** folder yang disinkron cloud, misalnya di `~/venvs/<nama-project>` (Mac/Linux) atau `C:\venvs\<nama-project>` (Windows), lalu tetap jalankan `python`/`uvicorn`/`streamlit` dari dalam folder project seperti biasa. Kode project boleh tetap di Google Drive, yang tidak boleh hanya folder `venv`-nya.

### Langkah-langkah (Mac/Linux)

```bash
# 1. Masuk ke folder project
cd "path/ke/churn-prediction-app"

# 2. Buat virtual environment DI LUAR folder Google Drive
python3 -m venv ~/venvs/churn-prediction-app

# 3. Aktifkan venv
source ~/venvs/churn-prediction-app/bin/activate

# 4. Upgrade pip (opsional tapi disarankan)
python -m pip install --upgrade pip

# 5. Install semua dependency dengan versi yang sudah dikunci
pip install -r requirements.txt
```

Setiap kali mau menjalankan project ini lagi (sesi terminal baru), aktifkan dulu venv-nya:

```bash
source ~/venvs/churn-prediction-app/bin/activate
```

Untuk keluar dari venv:

```bash
deactivate
```

### Langkah-langkah (Windows - PowerShell)

```powershell
# 1. Masuk ke folder project
cd "path\ke\churn-prediction-app"

# 2. Buat virtual environment DI LUAR folder Google Drive/OneDrive
python -m venv C:\venvs\churn-prediction-app

# 3. Aktifkan venv
C:\venvs\churn-prediction-app\Scripts\Activate.ps1

# 4. Upgrade pip (opsional tapi disarankan)
python -m pip install --upgrade pip

# 5. Install semua dependency dengan versi yang sudah dikunci
pip install -r requirements.txt
```

> Kalau PowerShell menolak menjalankan script aktivasi (`... is not digitally signed` atau error execution policy), jalankan sekali ini sebagai administrator, lalu ulangi langkah aktivasi:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

Setiap kali mau menjalankan project ini lagi:

```powershell
C:\venvs\churn-prediction-app\Scripts\Activate.ps1
```

Untuk keluar dari venv:

```powershell
deactivate
```

### Verifikasi instalasi

Setelah `pip install -r requirements.txt` selesai, pastikan model bisa dimuat tanpa error:

```bash
python -c "import joblib; joblib.load('churn_model.pkl'); print('OK')"
```

Kalau muncul `OK`, environment sudah siap dipakai.

## Menjalankan FastAPI

```bash
uvicorn main:app --reload
```

Buka `http://127.0.0.1:8000/docs` di browser untuk mengakses Swagger UI - dokumentasi interaktif yang otomatis dibuat FastAPI, bisa langsung dipakai untuk mencoba endpoint tanpa menulis kode client.

### Endpoint yang tersedia

| Method | Path | Deskripsi |
|---|---|---|
| GET | `/` | Cek API sudah aktif |
| POST | `/prediksi-churn` | Kirim data pelanggan, dapatkan hasil prediksi |
| GET | `/riwayat` | Lihat riwayat prediksi yang tersimpan di SQLite |

Contoh request ke `/prediksi-churn`:

```json
{
  "senior_citizen": 0,
  "tenure_bulan": 5,
  "internet_service": "Fiber optic",
  "contract": "Month-to-month",
  "payment_method": "Electronic check",
  "monthly_charges": 85.5,
  "total_charges": 420.0
}
```

Setiap prediksi otomatis disimpan ke `riwayat.db` (SQLite, dibuat otomatis saat pertama kali dijalankan).

## Menjalankan Streamlit

```bash
streamlit run app.py
```

Browser akan terbuka otomatis menampilkan form input data pelanggan dan hasil prediksi dalam bentuk visual (termasuk grafik probabilitas).

## Troubleshooting

Lihat dokumen `Panduan_Setup_dan_Troubleshooting_Sesi14.docx` di folder induk (`Batch 8/code/Sesi14_Model_Serving_dan_AI_Deployment/`) untuk panduan setup lengkap dan solusi masalah umum (port bentrok, module not found, model tidak ditemukan, dsb).

### Error `ImportError: dlopen(...): ... zero-fill section ...` saat import scipy/scikit-learn

Ini terjadi karena:
1. Folder `venv` dibuat di dalam folder yang disinkron cloud (Google Drive/OneDrive/Dropbox) sehingga file binary-nya rusak saat sinkronisasi, dan/atau
2. Versi `scipy` yang terpasang tidak kompatibel dengan versi macOS/Python yang dipakai.

Solusi:
1. Hapus venv yang lama, lalu buat ulang **di luar** folder cloud sesuai langkah di bagian [Instalasi](#instalasi).
2. Pastikan `requirements.txt` dengan versi yang sudah dikunci dipakai (`pip install -r requirements.txt`), jangan install tanpa versi.
3. Kalau error masih muncul, coba install ulang scipy saja: `pip install --force-reinstall scipy==1.14.1`.

## Konteks

Bagian dari materi Sesi 14 - Model Serving & AI Deployment, kurikulum Python Programming for AI Batch 8 (rubythalib.ai).
