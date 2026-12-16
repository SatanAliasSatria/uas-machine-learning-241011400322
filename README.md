# UAS Machine Learning

**Nama:** Satria Anggara  
**NIM:** 241011400322  
**Kelas:** Reg C

Repositori ini berisi pengerjaan Ujian Akhir Semester (UAS) mata kuliah **Machine Learning**. Implementasi utama menggunakan NumPy, pandas, dan matplotlib, dengan algoritma serta metrik yang dikerjakan secara manual sesuai ketentuan pada notebook.

## Isi Repositori

```text
uas-machine-learning-241011400322/
├── README.md
├── tugas_UAS_Satria_Anggara_241011400322_RegC.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

Pastikan ketiga file CSV tersedia di folder yang sama dengan notebook sebelum menjalankan seluruh kode.

## Teknologi dan Library

- Python
- NumPy
- pandas
- Matplotlib
- Jupyter Notebook

## Ruang Lingkup Pengerjaan

### Bagian A — K-Means Clustering

Pengelompokan pelanggan kedai kopi berdasarkan jumlah kunjungan per bulan dan rata-rata belanja per kunjungan.

Pekerjaan meliputi:
- Membaca, mengeksplorasi, dan memvisualisasikan data.
- Melakukan standardisasi fitur menggunakan implementasi `StandardScaler` berbasis NumPy.
- Mengimplementasikan K-Means dan fungsi pemilihan model terbaik berdasarkan inertia.
- Mengevaluasi jumlah cluster menggunakan Elbow Method dan Silhouette Score.
- Membuat profil cluster dan memprediksi cluster pelanggan baru.

**Ringkasan hasil:**
- Jumlah data: 120 pelanggan.
- Jumlah cluster terpilih: **K = 4**.
- Silhouette Score: **0,6325**.
- Cluster:
  1. Pelanggan jarang hemat — 30 pelanggan.
  2. Pelanggan jarang bernilai tinggi — 24 pelanggan.
  3. Pelanggan aktif hemat — 35 pelanggan.
  4. Pelanggan aktif bernilai tinggi — 31 pelanggan.
- Pelanggan baru yang paling dekat jaraknya dengan dua centroid berbeda adalah **P5**, dengan selisih jarak dua centroid terdekat sekitar **0,1689**.

### Bagian B — PCA dan Segmentasi Smartphone

Analisis tujuh fitur smartphone: harga, RAM, storage, kamera, baterai, berat, dan layar.

Pekerjaan meliputi:
- Analisis statistik dan korelasi fitur.
- Standardisasi data dan implementasi PCA.
- Analisis explained variance, scree plot, dan loading.
- Clustering pada data hasil PCA dan perbandingan dengan data tujuh fitur.
- Profiling segmen dan prediksi smartphone baru.

**Ringkasan hasil:**
- Jumlah data: **120 smartphone** dengan 7 fitur.
- Dua komponen utama menjelaskan **78,95%** variasi data.
- Tiga komponen utama diperlukan untuk mencapai minimal 80% variasi data (**85,81%**).
- Jumlah cluster terpilih pada ruang PCA: **K = 4**.
- Perbandingan hasil clustering PCA dan tujuh fitur menunjukkan **3 data berbeda** setelah penyelarasan label mayoritas.
- Segmen yang dihasilkan:
  - Menengah fokus kamera.
  - Premium / flagship.
  - Premium / flagship dengan karakteristik baterai dan performa tinggi.
  - Entry-level.

### Bagian C — Reinforcement Learning dengan Q-Learning

Penerapan Q-Learning pada lingkungan labirin (*GridWorld*) dengan sel kosong, dinding, lubang, titik awal, tujuan, dan lumpur.

Pekerjaan meliputi:
- Membaca dan memvisualisasikan peta labirin.
- Menambahkan reward khusus untuk sel lumpur.
- Menguji environment dan random agent.
- Melatih Q-Learning serta menampilkan learning curve.
- Memvisualisasikan value, policy, dan jalur yang dipelajari.
- Menguji pengaruh reward lumpur, learning rate (`alpha`), dan `epsilon_decay`.

**Ringkasan hasil:**
- Ukuran peta: **7 × 9**.
- Random agent: 52 episode mencapai goal, 930 episode berakhir di hole, dan 18 episode timeout dari 1.000 episode.
- Rata-rata reward 50 episode pertama: **-48,36**.
- Rata-rata reward 50 episode terakhir: **9,24**.
- Agent mulai mencapai goal minimal 90% pada jendela 25 episode sejak sekitar episode **193**.
- Jalur policy hasil training utama mencapai goal dalam **10 langkah**, dengan total reward **11**, dan tidak melewati lumpur.
- Reward lumpur yang diuji: -1, -2, -5, dan -10. Pada pengujian ini, penalti -1 dan -2 menghasilkan jalur melalui lumpur, sedangkan -5 dan -10 menghasilkan jalur tanpa lumpur.

## Cara Menjalankan

1. Clone atau unduh repositori ini.
2. Pastikan file notebook dan tiga dataset CSV berada dalam satu folder.
3. Buka folder menggunakan Jupyter Notebook atau JupyterLab.
4. Buka file `tugas_UAS_Satria_Anggara_241011400322_RegC.ipynb`.
5. Jalankan seluruh cell secara berurutan dari atas ke bawah.

Contoh instalasi library yang digunakan:

```bash
pip install numpy pandas matplotlib jupyter
```

Kemudian jalankan:

```bash
jupyter notebook
```

## Catatan

- Notebook menggunakan `RANDOM_STATE = 22`, sesuai dua digit terakhir NIM.
- Implementasi utama StandardScaler, K-Means, Silhouette Score, PCA, GridWorld, dan Q-Learning dibuat menggunakan NumPy sesuai instruksi tugas.
- Bagian bonus menggunakan scikit-learn sebagai pembanding hasil implementasi manual.
- Hasil ringkasan di README ini mengacu pada output yang tersimpan di notebook.

## Identitas

**Satria Anggara**  
**241011400322 — Reg C**
