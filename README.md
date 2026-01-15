# Bank-Marketing-Campaign

## Business Problem Understanding

Sebuah bank ingin melihat nasabah yang berpotensi untuk membuka akun term deposit. Term deposit sendiri merupakan salah satu tipe produk keuangan dengan alur nasabah mendepositkan sejumlah uang ke institusi dan dapat diambil di waktu yang telah ditentukan. Marketing campaign diperlukan untuk memperluas kemungkinan nasabah membuka akun term deposit.

Target 

1 : Membuka term deposit

0 : Tidak membuka term deposit

**Problem statement**

Proses marketing campaign dapat memakan waktu dan sumber daya yang lebih jika menargetkan semua orang tanpa penyaringan terlebih dahulu. Untuk itu, dalam meningkatkan efesiensi campaign, bank ingin mengetahui orang yang berpotensi menjadi term-deposit nasabah menggunakan Machine Learning

**Goals**

Berdasarkan permasalahan tersebut, bank ingin memprediksi kemungkinan seorang ingin membuka term deposit/tidak sehingga dapat memfokuskan campaign pada orang yang bersedia membuka term deposit.

Selain itu, bank ingin mengetahui apa faktor yang membuat seseorang bersedia membuka term deposit sehingga dapat membuat rencana yang lebih baik dalam menawarkan produk finansial tersebut.

**Analytical Approach**

Kita akan membangun model klasifikasi untuk membantu bank dalam memprediksi probabilitas seseorang bersedia membuka term deposit atau tidak

Kemudian menganalisis data untuk menemukan pola yang membedakan seseorang bersedia membuka term deposit dan yang tidak bersedia.

**Metric Evaluation**
Type 1 error: False Positive
konsekuensi: Melibatkan waktu dan sumber daya yang sia - sia

Type 2 error: False Negative
konsekuensi: Kehilangan customer potensial

Berdasarkan konsekuensinya, sebisa mungkin yang dapat dilakukan adalah membuat model yang dapat mengurangi cost campaign dan tidak membuat nasabah potensial berkurang. Karena ingin memprediksi kelas positif yang benar, maka metrik yang digunakan adalah roc_auc.

**Conclusion**
Model terbaik adalah LGBM dengan tunned hyperparameter

Berdasarkan hasil classification report yang sudah ada, dapat disimpulkan bahwa seandainya kita menggunakan model kita untuk memfilter/menyaring list nasabah yang akan kita coba tawarkan, maka model kita dapat mengurangi 80% nasabah yang tidak tertarik untuk membuka akun term deposit dan model akan mendapatkan 62% nasabah yang tertarik untuk membuka akun term deposit berdasarkan recallnya. dimana diantara 62% nasabah yang diprediksi, kemungkinan tebakan benar yaitu 74% berdasarkan angka precision. 

Masih ada 38% nasabah potensial tidak terprediksi dengan baik (berdasarkan recall) dan ada 26% yang ditawari tetapi sebenarnya tidak tertarik untuk membuka akun term deposit (berdasarkan precision).

Bila seandainya biaya untuk kampanye perorang adalah 100.000 dan jumlah nasabah sebanyak 200 orang (100 tertarik membuka akun term deposit dan 100 orang tidak tertarik membuka akun term deposit), maka hitungannya adalah sebagai berikut :

Tanpa model (semua orang ditawarkan) :
- semua yang tertarik, membuka akun term deposit karena semua ditawarkan (100 orang)
- biaya yang dikeluarkan : 100.000 x 200 = 20.000.000
- biaya yang terbuang : 100.000 x 100 = 10.000.000 (100 orang menolak)

Dengan model (hanya nasabah potensial yang terbentuk oleh model yang ditawarkan) :
- total nasabah potensial yang didapatkan sebanyak 62 orang
- biaya yang dikeluarkan (62 x 100.000) + (26 x 100.000) = 6.200.000 + 2.600.000  = 8.800.000
- biaya yang terbuang : 100.000 x 26 = 2.600.000

jumlah penghematan biaya oleh perusahaan jika menawarkan nasabah potensial menggunakan model dibandingkan tanpa model adalah sebesar 7.400.000 (10.000.000 - 2.600.000)

**Recommendation**
Dapat disimpulkan bahwa dalam model LGBM yang kita gunakan, fitur age adalah hal yang paling penting, kemudian diikuti balance, contact, housing, loan, dan seterusnya. Untuk itu, kita akan memfilter nasabah potensial berdasarkan umur, saldo tersedia, tipe komunikasi, dan pinjaman sehingga campaign lebih terarah dan cost-efficient.

Berdasarkan model dan feature importances yang terbentuk, bank dapat memfokuskan dan memprioritaskan kampanye pada:
1. Bulan kontak terakhir: nasabah yang diprediksi membuka akun term deposit terbanyak adalah nasabah yang dikontak terakhir pada bulan April, Agustus, dan seterusnya

2. Umur: nasabah potensial paling banyak berada pada umur produktif yaitu 26-35 tahun dan 36-45 tahun, diikuti oleh nasabah dengan usia diatas 56 tahun yang kemungkinan merupakan nasabah di fase pensiun. Selanjutnya diikuti oleh nasabah 46 - 55 tahun dan 18-25 tahun

3. Balance: nasabah potensial paling banyak yaitu nasabah dengan jumlah simpanan 0-1000, diikuti dengan nasabah dengan jumlah simpanan 1000-5000. Selain rentang itu, nasabah potensial cenderung berjumlah sedikit

4. Campaign: nasabah potensial paling banyak yaitu nasabah yang hanya dikontak sekali selama kampanye

5. Poutcome: nasabah potensial merupakan nasabah dengan status "sukses" pada kampanye sebelumnya

6. Housing: Kebanyakan nasabah potensial tidak memiliki angsuran rumah yang sedang dicicil

7. Contact: nasabah potensial paling banyak juga menggunakan ponsel sebagai alat komunikasi. Ini masuk akal karena ponsel lebih praktis untuk digunakan sehari - hari. Selanjutnya, nasabah menggunakan telfon sebagai alat komunikasi. Sebagian dikitnya tidak diketahui alat komunikasinya.

5. Loan: Kebanyakan nasabah potensial tidak memiliki angsuran atau pinjaman pribadi

Lalu, berdasarkan grafik yang terbentuk, kebanyakan nasabah potensial bekerja pada ranah manajemen, diikuti oleh teknik, admin, pensiunan, dan seterusnya.

Hal - hal yang dapat dilakukan untuk mengembangkan project ini dan modelnya lebih baik lagi:
- Menambah fitur ataupun kolom baru yang kemungkinan bisa berhubungan dengan ketertarikan dalam membuka akun term deposit, seperti jumlah keluarga yang ditanggung, profil risiko investor (low-risker, moderat, high-risker), gaji atau pendapatannya, dan lain - lain.

PPT: https://www.canva.com/design/DAG-QgwjHAY/8nf4mlUeRGCihzt4A4ea1g/edit?utm_content=DAG-QgwjHAY&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
