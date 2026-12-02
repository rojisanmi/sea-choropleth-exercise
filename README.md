# Visualisasi Geospasial Populasi Asia Tenggara (1960–2025)

Analisis dan visualisasi data demografis untuk **11 negara di Asia Tenggara** menggunakan *choropleth map* statis, *small multiples*, dan animasi *time-series* GIF. Proyek ini berfokus pada pemilihan proyeksi peta yang akurat secara kartografis serta penerapan skema klasifikasi warna yang jujur untuk membandingkan distribusi populasi, kepadatan penduduk, dan laju pertumbuhan antar-negara.

**Author:** Roji Ihsan Azmi

---

## Ringkasan Proyek

Pembuatan *choropleth map* di Asia Tenggara memiliki tantangan geografis tersendiri: kawasan ini membentang melintasi garis khatulistiwa (`10.91° LS – 28.52° LU`, `92.18° BT – 140.98° BT`) dan memiliki disparitas luas wilayah yang sangat ekstrem—mulai dari **Indonesia** (~1,86 juta km²) hingga **Singapura** (~483 km²) dan **Brunei** (~5.647 km²).

Proyek ini menjawab tantangan tersebut melalui tahapan berikut:
1. **Integrasi Data Spasial & Tabular** — Menggabungkan batas administratif negara (Natural Earth) dengan data populasi tahunan 1960–2025 (World Bank) menggunakan kode ISO-3 (`one-to-one validation`).
2. **Evaluasi & Pemilihan Proyeksi Peta** — Mengukur distorsi luas secara kuantitatif terhadap proyeksi *equal-area* global (`EPSG:6933`) untuk membandingkan *Mercator*, *Albers Equal-Area*, dan *Lambert Azimuthal Equal-Area*.
3. **Visualisasi Multi-Metrik** — Memetakan populasi absolut (*Fisher-Jenks*), kepadatan penduduk (*User-Defined Bins*), dan laju pertumbuhan tahunan majemuk / CAGR 2000–2024 (*Quantiles*).
4. **Analisis Temporal (1960–2025)** — Menyajikan *small multiples* dan animasi GIF dengan skala warna tetap (*fixed bins*) serta *ranking bar chart* pendamping agar pergeseran peringkat dan perubahan kelas terbaca jelas.

---

## Preview Visualisasi

### 1. Animasi Perubahan Populasi (1960–2025)
![Animasi Populasi Asia Tenggara 1960-2025](output/populasi_asia_tenggara_1960_2025.gif)

### 2. Perbandingan Proyeksi Peta
![Perbandingan Proyeksi](output/01_perbandingan_proyeksi.png)

### 3. Peta Tematik (Snapshot 2024)

| Populasi Absolut (`Fisher-Jenks`) | Kepadatan Penduduk (`Jiwa/km²`) | Laju Pertumbuhan CAGR (`2000–2024`) |
| :---: | :---: | :---: |
| ![Choropleth Populasi](output/02_choropleth_populasi.png) | ![Choropleth Kepadatan](output/03_choropleth_kepadatan.png) | ![Choropleth Pertumbuhan](output/04_choropleth_pertumbuhan.png) |

### 4. Perbandingan Antar-Tahun (*Small Multiples*)
![Small Multiples 1960-2024](output/05_small_multiples.png)

---

## Temuan Utama (*Key Insights*)

- **Pemilihan Proyeksi (*Lambert Azimuthal Equal-Area*):**
  Proyeksi *Mercator* (`EPSG:3395`) menggelembungkan luas negara di bagian utara kawasan (**Myanmar +15%**, **Laos +11%**, **Vietnam +10%**, **Thailand +8%**), yang dapat memicu bias persepsi visual pada *choropleth*. **Lambert Azimuthal Equal-Area** yang berpusat di `(115° BT, 5° LU)` dipilih karena mempertahankan rasio luas tepat `1.000` untuk seluruh negara sekaligus meminimalkan distorsi bentuk secara merata di kawasan yang berbentuk kompak dan melintasi khatulistiwa.
- **Dominasi Populasi vs Kepadatan:**
  Pada 2024, total penduduk kawasan mencapai sekitar **695 juta jiwa** (~3,2 kali lipat dibandingkan 215 juta pada 1960). **Indonesia** (~283,5 juta jiwa) menyumbang sekitar **41%** populasi kawasan, namun kepadatannya hanya **152 jiwa/km²**. Sebaliknya, **Singapura** (~6,0 juta jiwa) menempati kelas tersendiri dengan kepadatan **12.504 jiwa/km²**, diikuti **Filipina** (401 jiwa/km²) dan **Vietnam** (308 jiwa/km²) sebagai negara besar terpadat, sementara **Laos** menjadi yang terlengang (34 jiwa/km²).
- **Pergeseran Dinamika Pertumbuhan (CAGR 2000–2024):**
  Pertumbuhan tercepat dicatat oleh **Timor-Leste** (`2,66%/tahun`), **Malaysia** (`1,84%/tahun`), dan **Singapura** (`1,70%/tahun`). Sebaliknya, **Thailand** (`0,54%/tahun`) dan **Myanmar** (`0,77%/tahun`) tumbuh paling lambat—terlihat dari populasi Thailand yang mencapai puncak sekitar 71,7 juta pada 2022 lalu mulai melandai tipis.
- **Histori Peringkat Kawasan:**
  Berdasarkan *time-series* 1960–2025, **Filipina menyalip Vietnam pada tahun 1998** sebagai negara berpenduduk terbanyak kedua di Asia Tenggara, dan sejak itu posisi lima besar (Indonesia, Filipina, Vietnam, Thailand, Myanmar) bertahan stabil.

---

## Struktur Direktori

```text
.
├── choropleth_populasi_asia_tenggara.ipynb   # Notebook utama analisis & visualisasi
├── data/
│   ├── ne_50m_admin_0_countries.geojson      # Batas negara 1:50m (Natural Earth)
│   └── population.csv                        # Data populasi tahunan 1960–2025 (World Bank)
├── output/
│   ├── 01_perbandingan_proyeksi.png          # Komparasi Mercator, Albers, dan Lambert Azimuthal EA
│   ├── 02_choropleth_populasi.png            # Choropleth populasi (2024)
│   ├── 03_choropleth_kepadatan.png           # Choropleth kepadatan penduduk (2024)
│   ├── 04_choropleth_pertumbuhan.png         # Choropleth CAGR (2000–2024)
│   ├── 05_small_multiples.png                # Komparasi skala tetap (1960, 1980, 2000, 2024)
│   └── populasi_asia_tenggara_1960_2025.gif  # Animasi evolusi populasi & peringkat (1960–2025)
├── requirements.txt                          # Daftar dependensi Python
├── .gitignore
├── LICENSE
└── README.md
```

---

## Cara Menjalankan

1. **Clone repositori**
   ```bash
   git clone https://github.com/<username>/<repo-name>.git
   cd <repo-name>
   ```

2. **Buat virtual environment & instal dependensi**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate

   pip install -r requirements.txt
   ```

3. **Jalankan Jupyter Notebook**
   ```bash
   jupyter notebook choropleth_populasi_asia_tenggara.ipynb
   ```
   > **Catatan:** Data spasial dan populasi sudah tersedia secara lokal di folder `data/`. Jika folder `data/` kosong, notebook akan mengunduh otomatis dari sumber aslinya.

---

## Sumber Data & Teknologi

- **Data Spasial:** [Natural Earth Vector — `ne_50m_admin_0_countries.geojson`](https://github.com/nvkelso/natural-earth-vector)
- **Data Populasi:** [World Bank Population Data via `datasets/population`](https://github.com/datasets/population)
- **Tech Stack:** Python, GeoPandas, Geoplot, Cartopy, Mapclassify, Matplotlib, Pandas, NumPy, ImageIO, Jinja2

---

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
