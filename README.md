# Peramalan Time Series: International Airline Passengers

Repositori ini berisi notebook dan laporan tugas individu **Peramalan
Time Series** untuk mata kuliah Sains Manajemen.

## Identitas

-   **Nama:** Kesya Izumi
-   **NIM:** 24/533729/PA/22612
-   **Dataset:** International Airline Passengers
-   **Periode data:** Januari 1949--Desember 1960
-   **Frekuensi:** Bulanan
-   **Jumlah observasi:** 144
-   **Variabel:** `Passengers` (ribuan penumpang)

## Tujuan

Menerapkan dan membandingkan metode peramalan statistik klasik dan *soft
computing* pada data jumlah penumpang pesawat internasional. Performa
model dievaluasi menggunakan MAE, RMSE, dan MAPE.

## Metode

### Eksplorasi dan persiapan data

-   Visualisasi data dan dekomposisi multiplikatif.
-   Uji stasioneritas Augmented Dickey-Fuller (ADF).
-   Analisis ACF dan PACF.
-   Pembagian data secara kronologis: 115 observasi training dan 29
    observasi testing.

### Metode statistik klasik

1.  Naive Forecast
2.  Moving Average dengan jendela 12 bulan
3.  Simple Exponential Smoothing (SES)
4.  Holt-Winters dengan tren aditif dan musiman multiplikatif
5.  Regresi tren linear

### ARIMA

-   SARIMA ((0,1,1)(0,1,1)\_{12}) pada data log.
-   Diagnostik residual menggunakan uji Ljung-Box pada lag 12.

### Soft computing

-   Multi-Layer Perceptron (MLP), dengan dua hidden layer berukuran 32
    dan 16 neuron.
-   Long Short-Term Memory (LSTM), dengan satu lapisan LSTM berisi 32
    unit.
-   Kedua model menggunakan sliding window 12 observasi dan Min-Max
    Scaling yang di-fit hanya pada data training.
-   MLP dan LSTM masing-masing dijalankan tiga kali dengan random seed
    11, 22, dan 33.
-   Nilai MAE, RMSE, dan MAPE dihitung untuk setiap run, kemudian
    dirata-ratakan. Rata-rata prediksi digunakan untuk visualisasi.

## Hasil utama

Berdasarkan hasil evaluasi pada data testing, SARIMA menghasilkan error
terendah di antara metode yang dibandingkan.

  Metode                       MAE    RMSE     MAPE
  ------------------------ ------- ------- --------
  SARIMA                     12,95   16,15    2,89%
  Holt-Winters               21,96   26,04    4,82%
  MLP (rata-rata 3 run)      37,38   44,78    8,74%
  Linear Trend               55,99   73,80   12,07%
  LSTM (rata-rata 3 run)     66,21   78,21   14,73%
  SES                        81,45   93,13   20,20%
  Naive                      81,45   93,13   20,20%
  Moving Average             71,78   96,83   14,65%

*Catatan: angka ditampilkan dengan pembulatan dua desimal. Untuk MLP dan
LSTM, metrik merupakan rata-rata metrik dari tiga eksperimen, bukan
metrik yang dihitung dari rata-rata prediksi.*

## Sumber dataset

Dataset *International Airline Passengers* diperoleh dari:

[Brownlee - Airline Passengers
Dataset](https://github.com/jbrownlee/Datasets/blob/master/airline-passengers.csv)

## Catatan

-   Pembagian training dan testing mempertahankan urutan waktu dan tidak
    menggunakan pengacakan.
-   Parameter Min-Max Scaling dihitung hanya dari data training untuk
    menghindari *data leakage*.
-   Hasil evaluasi merepresentasikan performa pada periode testing yang
    digunakan dalam tugas ini; hasil tersebut tidak menjamin performa
    yang sama pada periode atau dataset lain.
