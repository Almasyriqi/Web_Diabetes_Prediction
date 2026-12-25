<div align="center">

<img src="docs/images/banner.svg" alt="Banner Diabetes Prediction: Random Forest, Streamlit, dan Pima Indians Dataset" width="100%">

**Aplikasi web yang memprediksi indikasi diabetes dari 8 data kesehatan, lengkap dengan skor probabilitasnya.**

![Python 3.9–3.11](https://img.shields.io/badge/Python-3.9--3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit 1.32.0](https://img.shields.io/badge/Streamlit-1.32.0-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![scikit-learn 1.2.2](https://img.shields.io/badge/scikit--learn-1.2.2-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas 2.3.3](https://img.shields.io/badge/pandas-2.3.3-150458?style=flat-square&logo=pandas&logoColor=white)
[![Lisensi MIT](https://img.shields.io/badge/Lisensi-MIT-2EA44F?style=flat-square)](LICENSE)

[Fitur](#-fitur-utama) •
[Cara Kerja](#-cara-kerja) •
[Instalasi](#-instalasi--menjalankan-secara-lokal) •
[Dokumentasi](#-dokumentasi) •
[FAQ](#-faq)

<br>

<img src="docs/images/01-halaman-utama.jpg" alt="Halaman utama aplikasi dengan slider input di sidebar kiri" width="90%">

</div>

<br>

> [!WARNING]
> Aplikasi ini adalah alat bantu edukatif, **bukan** alat diagnosis medis. Hasilnya tidak menggantikan pemeriksaan dan konsultasi dengan tenaga medis profesional.

## ✨ Fitur Utama

| | Fitur | Penjelasan |
|:-:|---|---|
| 🎯 | **Prediksi dengan probabilitas** | Hasil tampil sebagai label "Terindikasi Diabetes" atau "Tidak Terindikasi Diabetes" beserta tingkat keyakinan model. |
| 🔢 | **Input interaktif** | Delapan slider di sidebar. Hasil langsung diperbarui setiap kali slider digeser. |
| 📈 | **Eksplorasi dataset** | Tabel data mentah, statistik deskriptif, dan bar chart dalam satu halaman. |
| ⚡ | **Respons cepat** | Dataset dan model disimpan di cache, jadi model tidak dilatih ulang pada setiap interaksi. |
| 🌙 | **Dark mode** | Tema gelap aktif secara default. |

Penjelasan teknis tiap fitur ada di [`docs/FEATURES.md`](docs/FEATURES.md).

## 📸 Tampilan Aplikasi

<table>
  <tr>
    <th width="30%">Input di sidebar</th>
    <th width="70%">Hasil</th>
  </tr>
  <tr>
    <td rowspan="3" align="center" valign="top">
      <img src="docs/images/03-sidebar-input.png" alt="Sidebar berisi 8 slider data kesehatan" width="240">
    </td>
    <td>
      <b>Akurasi model</b><br><br>
      <img src="docs/images/readme/akurasi-model.png" alt="Skor akurasi model pada data uji: 77,08%">
    </td>
  </tr>
  <tr>
    <td>
      <b>Contoh hasil dengan nilai default</b><br><br>
      <img src="docs/images/readme/hasil-tidak-diabetes.png" alt="Hasil klasifikasi: Tidak Terindikasi Diabetes, probabilitas 83%">
    </td>
  </tr>
  <tr>
    <td>
      <b>Contoh hasil dengan profil risiko tinggi</b><br><br>
      <img src="docs/images/readme/hasil-terindikasi-diabetes.png" alt="Hasil klasifikasi: Terindikasi Diabetes, probabilitas 70%">
    </td>
  </tr>
</table>

Panduan pemakaian langkah demi langkah ada di [Manual Book](docs/MANUAL_BOOK.md).

## 🧠 Cara Kerja

```mermaid
flowchart LR
    A[("diabetes.csv<br/>768 baris")] --> B["Bagi data<br/>75% latih, 25% uji"]
    B -->|data latih| C["Random Forest"]
    B -->|data uji| D["Skor akurasi"]
    C --> D
    E["8 slider<br/>di sidebar"] --> F["Prediksi"]
    C --> F
    F --> G["Label dan<br/>probabilitas"]
```

Alur lengkapnya, termasuk perilaku *rerun* dan cache Streamlit, dijelaskan di [`docs/FLOWMAP.md`](docs/FLOWMAP.md).

## 📊 Dataset & Model

Model dilatih dengan dataset **Pima Indians Diabetes** yang tersimpan di [`diabetes.csv`](diabetes.csv).

| Aspek | Keterangan |
|---|---|
| **Jumlah data** | 768 baris (500 tidak diabetes, 268 diabetes) |
| **Fitur** | 8 parameter kesehatan |
| **Label** | `Outcome`: `0` = tidak diabetes, `1` = diabetes |
| **Algoritma** | `RandomForestClassifier` dengan `random_state=0` |
| **Akurasi** | 77,08% pada data uji (192 baris) |

<details>
<summary><b>Arti dan rentang nilai 8 parameter input</b></summary>

<br>

| Slider | Arti | Rentang | Default |
|---|---|---|---|
| `pregnancies` | Jumlah kehamilan | 0 – 17 | 3 |
| `glucose` | Kadar glukosa plasma | 0 – 199 | 117 |
| `blood_pressure` | Tekanan darah diastolik (mm Hg) | 0 – 122 | 72 |
| `skin_thickness` | Ketebalan lipatan kulit trisep (mm) | 0 – 99 | 23 |
| `insulin` | Kadar insulin serum 2 jam (mu U/ml) | 0 – 846 | 30 |
| `BMI` | Indeks massa tubuh | 0 – 67,1 | 32 |
| `DPF` | Diabetes Pedigree Function (skor riwayat diabetes keluarga) | 0,078 – 2,42 | 0,3725 |
| `age` | Usia (tahun) | 21 – 81 | 29 |

</details>

<a id="instalasi--menjalankan-secara-lokal"></a>

## 🚀 Instalasi & Menjalankan Secara Lokal

**Prasyarat:** Git dan Python 3.9, 3.10, atau 3.11.

1. Clone repository ini:

   ```bash
   git clone https://github.com/Almasyriqi/Web_Diabetes_Prediction.git
   cd Web_Diabetes_Prediction
   ```

2. Buat virtual environment agar versi library tidak bentrok dengan project lain:

   ```bash
   python -m venv venv
   ```

3. Aktifkan virtual environment.

   Windows:

   ```powershell
   venv\Scripts\activate
   ```

   macOS / Linux:

   ```bash
   source venv/bin/activate
   ```

4. Pasang dependency:

   ```bash
   pip install -r requirements.txt
   ```

5. Jalankan aplikasi:

   ```bash
   streamlit run WebApp.py
   ```

6. Buka <http://localhost:8501> di browser.

> [!TIP]
> Saat pertama kali dijalankan, Streamlit bisa menanyakan alamat email di terminal. Tekan <kbd>Enter</kbd> untuk melewatinya.

## 🔧 Tech Stack

| Komponen | Teknologi | Versi |
|---|---|---|
| UI & server | [Streamlit](https://streamlit.io/) | 1.32.0 |
| Machine learning | [scikit-learn](https://scikit-learn.org/) | 1.2.2 |
| Pengolahan data | [pandas](https://pandas.pydata.org/) | 2.3.3 |
| Pengolahan gambar | [Pillow](https://python-pillow.org/) | 9.5.0 |

## 📁 Struktur Project

Seluruh kode aplikasi ada di satu file, [`WebApp.py`](WebApp.py).

<details>
<summary><b>Lihat struktur folder</b></summary>

<br>

```
Web_Diabetes_Prediction/
├── .streamlit/
│   └── config.toml        # Konfigurasi tema Streamlit (dark mode)
├── docs/
│   ├── images/            # Banner README dan screenshot aplikasi
│   ├── FEATURES.md        # Daftar & penjelasan fitur
│   ├── FLOWMAP.md         # Alur aplikasi
│   ├── MANUAL_BOOK.md     # Panduan pengguna bergambar
│   ├── MANUAL_BOOK.pdf    # Versi PDF dari manual book
│   └── SRS.md             # Software Requirement Specification
├── diabetes.csv           # Dataset Pima Indians Diabetes
├── jti.jpg                # Banner yang tampil di halaman aplikasi
├── LICENSE                # Lisensi MIT
├── Readme.md
├── requirements.txt       # Daftar dependency Python
└── WebApp.py              # Entry point dan seluruh kode aplikasi
```

</details>

## 📚 Dokumentasi

| Dokumen | Cocok untuk |
|---|---|
| [Manual Book](docs/MANUAL_BOOK.md) ([PDF](docs/MANUAL_BOOK.pdf)) | Pengguna yang ingin langsung memakai aplikasi |
| [Daftar Fitur](docs/FEATURES.md) | Pembaca yang ingin tahu cara kerja tiap fitur |
| [Flow Map](docs/FLOWMAP.md) | Pengembang yang ingin memahami alur eksekusi |
| [SRS](docs/SRS.md) | Pengembang yang ingin melanjutkan project ini |

## ❓ FAQ

<details>
<summary><b>Instalasi scikit-learn gagal. Apa penyebabnya?</b></summary>

<br>

Kemungkinan besar versi Python Anda 3.12 atau lebih baru. scikit-learn 1.2.2 hanya menyediakan paket siap pasang sampai Python 3.11. Buat ulang virtual environment dengan Python 3.9, 3.10, atau 3.11.

</details>

<details>
<summary><b>Muncul error <code>numpy.core.multiarray failed to import</code></b></summary>

<br>

Error ini muncul bila NumPy 2.x terpasang, sedangkan scikit-learn 1.2.2 membutuhkan NumPy 1.x. Biasanya terjadi karena aplikasi dijalankan dengan Python global. Aktifkan virtual environment, lalu ulangi langkah 4 pada bagian instalasi.

</details>

<details>
<summary><b>Port 8501 sudah dipakai. Bagaimana menggantinya?</b></summary>

<br>

Tentukan port lain saat menjalankan aplikasi:

```bash
streamlit run WebApp.py --server.port 8502
```

</details>

<details>
<summary><b>Apakah data yang saya masukkan disimpan?</b></summary>

<br>

Tidak. Nilai slider hanya dipakai selama sesi berjalan dan tidak ditulis ke file maupun database.

</details>

## 📌 Keterbatasan & Roadmap

Project ini berawal dari tugas kuliah dan masih berupa prototipe. Rencana pengembangannya:

- [ ] Deploy ke Streamlit Community Cloud agar bisa dicoba tanpa instalasi
- [ ] Tambah automated test dan CI untuk memeriksa setiap perubahan kode
- [ ] Simpan model terlatih ke file agar tidak dilatih ulang saat server di-restart
- [ ] Tangani nilai `0` yang tidak wajar di dataset, misalnya pada 374 dari 768 data insulin, yang kemungkinan besar berarti data tidak tercatat

Catatan teknis lengkapnya ada di [SRS bagian Known Issues](docs/SRS.md#6-known-issues--batasan-teknis-saat-ini).

## 📄 Lisensi

Kode project ini dirilis di bawah [lisensi MIT](LICENSE). Lisensi tersebut tidak mencakup dataset Pima Indians Diabetes dan gambar `jti.jpg`, yang tetap menjadi hak pemiliknya masing-masing.
