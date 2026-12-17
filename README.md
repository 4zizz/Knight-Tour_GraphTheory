# Knight's Tour – Backtracking Algorithm

## Deskripsi Proyek

Notebook ini merupakan implementasi penyelesaian permasalahan **Knight's Tour** menggunakan algoritma **Backtracking** yang dikombinasikan dengan heuristik **Warnsdorff's Rule** dan metode **Random Restart**.

Knight's Tour merupakan permasalahan pada permainan catur yang mengharuskan bidak kuda mengunjungi seluruh kotak pada papan catur tepat satu kali. Pergerakan kuda mengikuti aturan catur, yaitu bergerak dua kotak ke satu arah dan satu kotak ke arah lainnya.

Pada praktikum ini, program menggunakan papan catur berukuran 8 × 8 yang terdiri dari 64 kotak. Program mencari dan menampilkan dua jenis penyelesaian, yaitu Open Tour dan Closed Tour.

## Tujuan

1. Mengimplementasikan algoritma Backtracking untuk menyelesaikan permasalahan Knight's Tour.
2. Menerapkan Warnsdorff's Rule sebagai heuristik untuk menentukan prioritas langkah kuda.
3. Menggunakan Random Restart untuk mencoba kembali pencarian ketika suatu percobaan mengalami jalan buntu atau mencapai batas node.
4. Menemukan rute perjalanan kuda yang mengunjungi seluruh kotak papan tepat satu kali.
5. Menyelesaikan permasalahan Open Tour dan Closed Tour.
6. Memvalidasi kebenaran rute yang dihasilkan.
7. Menampilkan urutan perjalanan kuda dalam bentuk matriks dan visualisasi papan catur.

## Konsep dan Metode

### 1. Knight's Tour

Knight's Tour memiliki dua jenis penyelesaian:

- **Open Tour:** Kuda harus mengunjungi seluruh 64 kotak tepat satu kali, tetapi posisi akhir tidak diwajibkan dapat kembali ke posisi awal dalam satu gerakan.
- **Closed Tour:** Kuda harus mengunjungi seluruh 64 kotak tepat satu kali dan posisi akhir harus dapat terhubung kembali ke posisi awal menggunakan satu gerakan kuda yang valid.

Pada implementasi ini, posisi awal kuda ditentukan pada koordinat `(0, 0)`.

### 2. Backtracking

Backtracking merupakan metode pencarian yang mencoba berbagai kemungkinan solusi secara bertahap.

Cara kerjanya:

1. Memulai perjalanan dari posisi awal kuda.
2. Memeriksa seluruh kemungkinan gerakan yang masih valid.
3. Memilih salah satu posisi tujuan dan menandainya sebagai telah dikunjungi.
4. Melanjutkan pencarian secara rekursif.
5. Jika ditemukan jalan buntu, program membatalkan langkah terakhir dan mencoba kemungkinan gerakan lainnya.
6. Proses berlanjut sampai seluruh kotak berhasil dikunjungi atau batas pencarian tercapai.

### 3. Warnsdorff's Rule

Warnsdorff's Rule merupakan heuristik yang digunakan untuk menentukan prioritas gerakan kuda.

Aturannya adalah memilih kotak tujuan yang memiliki jumlah kemungkinan gerakan lanjutan paling sedikit.

Dengan memprioritaskan kotak yang memiliki pilihan gerakan terbatas, program berusaha mengurangi kemungkinan terjebak pada jalan buntu.

Pada implementasi ini, kandidat gerakan diurutkan berdasarkan jumlah langkah legal yang tersedia dari setiap posisi tujuan.

### 4. Random Restart

Random Restart digunakan untuk meningkatkan peluang menemukan solusi ketika proses pencarian sebelumnya mengalami jalan buntu atau mencapai batas node.

Mekanismenya:

- Kandidat gerakan diacak sebelum diurutkan menggunakan Warnsdorff's Rule.
- Pengacakan digunakan sebagai penentu prioritas ketika beberapa kandidat memiliki jumlah gerakan lanjutan yang sama.
- Setiap percobaan menggunakan seed berbeda berdasarkan `SEED + attempt`.
- Jika suatu percobaan mencapai batas node, pencarian dimulai kembali dari posisi awal.
- Pencarian dihentikan ketika solusi ditemukan, jumlah percobaan maksimum tercapai, atau batas waktu terlampaui.

Dengan kombinasi tersebut, program tetap menggunakan prioritas Warnsdorff's Rule sekaligus memberikan variasi urutan kandidat pada setiap percobaan.

## Teknologi dan Library

Program dibuat menggunakan Python dengan beberapa library berikut:

- `time` – mengukur waktu eksekusi dan membatasi durasi pencarian.
- `random` – mengacak kandidat gerakan dan mengatur seed untuk Random Restart.
- `math` – melakukan validasi nilai numerik.
- `sys` – memeriksa batas kedalaman rekursi Python.
- `matplotlib.pyplot` – membuat visualisasi perjalanan kuda.
- `matplotlib.patches.Rectangle` – menggambar kotak-kotak papan catur.

## Konfigurasi Program

Pengaturan utama yang digunakan dalam implementasi:

| Parameter | Nilai | Keterangan |
|---|---|---|
| `N` | 8 | Ukuran papan catur 8 × 8. |
| `START` | `(0, 0)` | Posisi awal kuda. |
| `SEED` | 42 | Seed awal untuk pengacakan. |
| `MAX_RESTARTS` | 100 | Jumlah maksimal percobaan pencarian. |
| `MAX_NODES_PER_RESTART` | 200.000 | Batas node untuk setiap percobaan. |
| `TIME_LIMIT_SECONDS` | 20 | Batas waktu keseluruhan pencarian dalam detik. |

Parameter tersebut dapat diubah melalui bagian konfigurasi pada notebook.

## Fitur Program

| Fitur | Deskripsi |
|---|---|
| Open Tour | Mencari rute perjalanan kuda tanpa syarat kembali ke posisi awal. |
| Closed Tour | Mencari rute perjalanan kuda dengan syarat posisi akhir dapat kembali ke posisi awal. |
| Backtracking | Mengeksplorasi kemungkinan gerakan dan membatalkan langkah ketika menemukan jalan buntu. |
| Warnsdorff's Rule | Memprioritaskan gerakan dengan jumlah kemungkinan langkah lanjutan paling sedikit. |
| Random Restart | Mengulangi pencarian dengan seed berbeda apabila percobaan sebelumnya gagal. |
| Path Validation | Memeriksa apakah rute memenuhi seluruh aturan Knight's Tour. |
| Board Matrix | Menampilkan nomor urutan langkah kuda dalam bentuk matriks 8 × 8. |
| Board Visualization | Menampilkan visualisasi perjalanan kuda pada papan catur. |
| Execution Analysis | Menampilkan status solusi, jumlah percobaan, jumlah node, dan waktu eksekusi. |
| Closed Tour Path | Menampilkan garis putus-putus dari posisi akhir menuju posisi awal pada visualisasi Closed Tour. |

## Cara Menjalankan

1. Buka file `Praktikum_2_TG.ipynb` menggunakan Google Colab atau Jupyter Notebook.
2. Pastikan library Matplotlib sudah tersedia. Jika belum, jalankan perintah berikut:

   ```python
   %pip install matplotlib
