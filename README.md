Prediksi Jangkauan Kendaraan Listrik Menggunakan Jaringan Saraf Tiruan Backpropagation dengan Perbandingan Linear Regression dan Random Forest
Repositori ini berisi dataset dan notebook penelitian yang membandingkan kinerja algoritma Jaringan Saraf Tiruan (JST) menggunakan Backpropagation dengan Linear Regression dan Random Forest dalam memprediksi jangkauan kendaraan listrik (Electric Vehicle Range). Penelitian dilakukan melalui pengujian model awal dan optimasi hyperparameter untuk memperoleh konfigurasi model terbaik. Evaluasi dilakukan menggunakan GroupKFold 5-Fold berdasarkan merek kendaraan untuk menguji kemampuan generalisasi model terhadap merek yang tidak terdapat pada data latih.
Dataset
Dataset yang digunakan adalah Electric Vehicle Specs Dataset 2025 yang diperoleh dari Kaggle. Dataset awal terdiri atas 478 data kendaraan dengan 10 kolom yang mencakup informasi spesifikasi teknis kendaraan listrik.

Penelitian menggunakan lima fitur sebagai variabel input dan satu variabel target, yaitu range_km.
Variabel	Nama Kolom	Keterangan
Fitur 1	battery_capacity_kWh	Kapasitas baterai kendaraan (kWh)
Fitur 2	top_speed_kmh	Kecepatan maksimum kendaraan (km/jam)
Fitur 3	acceleration_0_100_s	Waktu akselerasi 0–100 km/jam
Fitur 4	torque_nm	Torsi kendaraan (Nm)
Fitur 5	efficiency_wh_per_km	Efisiensi energi kendaraan (Wh/km)
Target	range_km	Jangkauan kendaraan listrik (km)
Pengelompokan	brand	Merek kendaraan untuk pembagian GroupKFold

Berdasarkan pemeriksaan kualitas data, diperoleh informasi sebagai berikut:
Keterangan	Jumlah
Jumlah data awal	478
Jumlah kolom	10
Jumlah merek kendaraan	59
Missing value torque_nm	7
Missing value number_of_cells	202
Missing value model	1
Data duplikat	0
Missing value range_km	0

Kolom number_of_cells, model, dan battery_type tidak digunakan dalam pemodelan. Penelitian hanya menggunakan lima fitur teknis yang telah ditentukan. Missing value pada fitur torque_nm ditangani menggunakan imputasi median pada setiap proses pelatihan.
Konfigurasi Eksperimen
Dataset dibagi menggunakan GroupKFold 5-Fold berdasarkan kolom brand. Pembagian ini bertujuan agar kendaraan dengan merek yang sama tidak muncul secara bersamaan pada data latih dan data uji dalam fold yang sama.

Penelitian menggunakan tiga model regresi dengan skenario pengujian sebagai berikut:

1. Backpropagation (JST)

Backpropagation diimplementasikan menggunakan MLPRegressor dari Scikit-learn. Model awal menggunakan satu hidden layer dengan 16 neuron.

Konfigurasi model awal:
- Hidden layer: (16,)
- Activation: logistic
- Solver: adam
- Learning rate: 0.001
- Maksimum iterasi: 2000
- Random state: 42
Normalisasi fitur dilakukan menggunakan MinMaxScaler. Target juga dinormalisasi sebelum proses pelatihan dan dikembalikan ke skala kilometer setelah prediksi.

Optimasi hyperparameter dilakukan menggunakan RandomizedSearchCV dengan 20 kombinasi percobaan dan GroupKFold 3-Fold pada data latih.

Parameter yang diuji meliputi:
- Hidden layer: (8,), (16,), (32,), (32, 16).
- Activation: relu, tanh, logistic.
- Learning rate: 0.0005, 0.001, 0.01.
- Alpha: 0.0001, 0.001, 0.01.
Konfigurasi terbaik yang diperoleh:
- Hidden layer: (32,)
- Activation: tanh
- Learning rate: 0.01
- Alpha: 0.001
2. Linear Regression

Linear Regression digunakan sebagai model baseline untuk mengetahui kemampuan prediksi menggunakan pendekatan hubungan linear antara spesifikasi kendaraan dan jangkauan kendaraan listrik.

Konfigurasi yang digunakan:
- Model: LinearRegression
- Imputasi: Median
- Normalisasi fitur: MinMaxScaler
- Evaluasi: GroupKFold 5-Fold
Linear Regression digunakan sebagai pembanding terhadap model Backpropagation dan Random Forest.

3. Random Forest

Random Forest digunakan sebagai model pembanding untuk memprediksi jangkauan kendaraan listrik berdasarkan kombinasi beberapa decision tree.

Konfigurasi model awal:
- n_estimators: 200
- max_depth: None
- min_samples_split: 2
- min_samples_leaf: 1
- random_state: 42
Optimasi hyperparameter dilakukan menggunakan RandomizedSearchCV dengan 20 kombinasi percobaan dan GroupKFold 3-Fold.

Parameter yang diuji:
- n_estimators: 100, 200, 300, 500.
- max_depth: None, 5, 10, 15, 20.
- min_samples_split: 2, 5, 10.
- min_samples_leaf: 1, 2, 4.
- max_features: sqrt, 1.0.
Konfigurasi terbaik yang diperoleh:
- n_estimators: 300
- max_depth: None
- min_samples_split: 5
- min_samples_leaf: 1
- max_features: 1.0
Evaluasi Model
Evaluasi kinerja model dilakukan menggunakan tiga metrik, yaitu:
- Mean Absolute Error (MAE): mengukur rata-rata kesalahan absolut antara hasil prediksi dan nilai aktual. Nilai yang lebih rendah menunjukkan kesalahan prediksi yang lebih kecil.
- Root Mean Squared Error (RMSE): mengukur besarnya kesalahan prediksi dengan memberikan penalti lebih besar pada kesalahan yang tinggi. Nilai yang lebih rendah menunjukkan kinerja yang lebih baik.
- R-squared (R²): mengukur kemampuan model dalam menjelaskan variasi jangkauan kendaraan listrik. Nilai yang semakin mendekati 1 menunjukkan kemampuan model yang semakin baik.
Evaluasi dilakukan pada setiap fold, kemudian hasil MAE, RMSE, dan R² dirata-ratakan untuk memperoleh nilai akhir masing-masing model.
Ringkasan Hasil
Hasil perbandingan seluruh model berdasarkan rata-rata evaluasi GroupKFold 5-Fold adalah sebagai berikut:
Model	MAE (km)	RMSE (km)	R²
Linear Regression (Baseline)	26,1886	35,2034	0,8727
Backpropagation (Awal)	74,0872	90,2881	0,2128
Backpropagation (Optimasi)	26,5703	35,0174	0,8787
Random Forest (Awal)	24,0296	33,1980	0,8935
Random Forest (Optimasi)	24,1466	33,3424	0,8924

Hasil Optimasi Backpropagation
Metrik	Sebelum Optimasi	Sesudah Optimasi
MAE (km)	74,0872	26,5703
RMSE (km)	90,2881	35,0174
R²	0,2128	0,8787

Hasil pengujian menunjukkan bahwa optimasi hyperparameter meningkatkan kinerja Backpropagation secara signifikan. Nilai MAE dan RMSE mengalami penurunan, sedangkan R² meningkat dari 0,2128 menjadi 0,8787.

Hasil Optimasi Random Forest
Metrik	Sebelum Optimasi	Sesudah Optimasi
MAE (km)	24,0296	24,1466
RMSE (km)	33,1980	33,3424
R²	0,8935	0,8924

Pada eksperimen ini, optimasi Random Forest belum menghasilkan peningkatan kinerja dibandingkan model awal. Nilai MAE dan RMSE sedikit meningkat, sedangkan R² sedikit menurun.

Berdasarkan keseluruhan hasil pengujian, Random Forest dengan konfigurasi awal menghasilkan kinerja terbaik dengan MAE sebesar 24,0296 km, RMSE sebesar 33,1980 km, dan R² sebesar 0,8935.

Sementara itu, Backpropagation setelah optimasi berhasil meningkatkan kemampuan prediksinya dan menghasilkan nilai R² sebesar 0,8787. Hasil ini menunjukkan bahwa optimasi hyperparameter memberikan pengaruh terhadap peningkatan kinerja JST dalam memprediksi jangkauan kendaraan listrik.
Cara Menjalankan
1. Unduh atau clone repositori:
   git clone https://github.com/ceyshaalkalifiramadani/KELOMPOK7_JST.git
2. Buka folder repositori menggunakan Visual Studio Code (VS Code).
3. Pastikan Python sudah terinstal serta ekstensi Python dan Jupyter tersedia di VS Code.
4. Instal pustaka yang digunakan melalui terminal VS Code:
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter ipykernel
5. Pastikan file electric_vehicles_spec_2025.csv berada pada direktori yang sama dengan notebook.
6. Buka notebook Experimen(4).ipynb di VS Code.
7. Pilih Python Kernel yang digunakan pada bagian kanan atas notebook.
8. Jalankan seluruh sel menggunakan tombol Run All atau jalankan setiap sel secara berurutan dari atas ke bawah.
Notebook akan menjalankan pemeriksaan dataset, preprocessing, pembagian data, pelatihan Backpropagation, Linear Regression, Random Forest, optimasi hyperparameter, evaluasi model, dan visualisasi hasil prediksi.
Keterbatasan
Beberapa keterbatasan dalam penelitian ini meliputi:
1. Dataset yang digunakan hanya terdiri atas 478 data kendaraan listrik dengan 59 merek, sehingga cakupan data masih terbatas.
2. Fitur prediksi hanya menggunakan lima spesifikasi teknis kendaraan, yaitu kapasitas baterai, kecepatan maksimum, akselerasi, torsi, dan efisiensi energi.
3. Pembagian data menggunakan GroupKFold berdasarkan merek kendaraan sehingga hasil pengujian berfokus pada kemampuan generalisasi terhadap merek yang tidak terdapat dalam data latih.
4. Optimasi Backpropagation dibatasi pada variasi hidden layer, fungsi aktivasi, learning rate, dan alpha yang telah ditentukan.
5. Optimasi Random Forest pada eksperimen ini belum menghasilkan peningkatan dibandingkan konfigurasi awal.
6. Penelitian hanya membandingkan tiga model, yaitu Backpropagation, Linear Regression, dan Random Forest, sehingga belum mencakup algoritma regresi lainnya.
7. Hasil prediksi dapat dipengaruhi oleh karakteristik dan keterbatasan dataset yang digunakan.
Penelitian selanjutnya dapat menggunakan dataset kendaraan listrik dengan jumlah data dan variasi merek yang lebih banyak, menambahkan fitur teknis lainnya, serta menguji variasi arsitektur JST dan hyperparameter yang lebih luas untuk memperoleh hasil prediksi yang lebih optimal.
