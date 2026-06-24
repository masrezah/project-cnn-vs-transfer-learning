# CNN vs Transfer Learning untuk Klasifikasi Citra

![Python](https://img.shields.io/badge/Python-3.10-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Identitas

| Keterangan | Isi |
|---|---|
| Nama | **Fathan Rezah Ardhiansa** |
| NIM | **432022611015** |
| Mata Kuliah | **Pembelajaran Mesin 2** |
| Topik | **CNN vs Transfer Learning untuk Klasifikasi Citra** |

## Deskripsi Proyek

Proyek ini membandingkan dua pendekatan deep learning dalam tugas klasifikasi citra dua kelas, yaitu **Cat** dan **Dog**. Pendekatan yang dibandingkan meliputi model **Convolutional Neural Network (CNN) from scratch** dan model **transfer learning** berbasis **MobileNetV2**.

Tujuan utama proyek ini adalah menganalisis perbedaan performa kedua pendekatan berdasarkan beberapa aspek, yaitu akurasi, loss, stabilitas proses training, risiko overfitting, waktu training, jumlah parameter, serta kesesuaian model terhadap karakteristik dataset.

## Pendekatan yang Digunakan

### 1. CNN from Scratch

Pada pendekatan ini, model CNN dibangun secara manual tanpa menggunakan pretrained model. Arsitektur model dirancang untuk mempelajari fitur visual langsung dari dataset, mulai dari pola sederhana seperti tepi dan tekstur hingga fitur yang lebih kompleks.

Komponen utama yang digunakan dalam model CNN meliputi:

- Convolution layer
- Pooling layer
- Activation function ReLU
- Flatten layer
- Dense layer
- Dropout
- Output layer dengan aktivasi sigmoid

Pendekatan CNN from scratch digunakan untuk melihat sejauh mana model mampu belajar fitur visual secara mandiri dari data yang tersedia.

### 2. Transfer Learning

Pada pendekatan transfer learning, model menggunakan **MobileNetV2** sebagai pretrained model yang telah dilatih sebelumnya pada dataset ImageNet. MobileNetV2 digunakan sebagai feature extractor, kemudian ditambahkan classifier baru untuk menyesuaikan model dengan tugas klasifikasi dua kelas.

Strategi yang digunakan meliputi:

- Feature extraction
- Penambahan classifier baru
- Fine-tuning pada sebagian layer atas
- Evaluasi performa model pada data testing

MobileNetV2 dipilih karena memiliki arsitektur yang ringan, efisien, dan sesuai untuk eksperimen klasifikasi citra dengan keterbatasan waktu serta sumber daya komputasi.

## Dataset

| Eksperimen | Dataset | Kelas | Sumber |
|---|---|---|---|
| CNN from Scratch | CIFAR-10 | Cat dan Dog | https://www.cs.toronto.edu/~kriz/cifar.html |
| Transfer Learning | Cats vs Dogs | Cat dan Dog | https://www.tensorflow.org/datasets/catalog/cats_vs_dogs |

Dataset dibagi menjadi tiga bagian sebagai berikut.

| Jenis Data | Proporsi |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

## Struktur Repository

```text
project-cnn-vs-transfer-learning/
├── notebook/
│   └── cnn_vs_transfer_learning.ipynb
├── report/
│   └── laporan.pdf
├── results/
│   ├── cnn_accuracy.png
│   ├── cnn_loss.png
│   ├── cnn_confusion_matrix.png
│   ├── transfer_learning_accuracy.png
│   ├── transfer_learning_loss.png
│   ├── transfer_learning_confusion_matrix.png
│   └── tabel_perbandingan_model.csv
├── link_dataset.txt
├── README.md
└── requirements.txt
```

## Cara Menjalankan Proyek

### 1. Clone Repository

```bash
git clone https://github.com/username/project-cnn-vs-transfer-learning.git
cd project-cnn-vs-transfer-learning
```

### 2. Install Library

```bash
pip install -r requirements.txt
```

### 3. Jalankan Notebook

Buka file notebook berikut:

```text
notebook/cnn_vs_transfer_learning.ipynb
```

Notebook dapat dijalankan melalui:

- Kaggle Notebook
- Google Colab
- Jupyter Notebook lokal

Penggunaan GPU sangat disarankan agar proses training berjalan lebih cepat, terutama pada tahap fine-tuning model transfer learning.

## Requirements

Library utama yang digunakan dalam proyek ini adalah:

```text
tensorflow
tensorflow-datasets
numpy
pandas
matplotlib
scikit-learn
```

## Hasil Eksperimen

### Perbandingan Model

| Aspek | CNN from Scratch | Transfer Learning |
|---|---:|---:|
| Akurasi Training | 0.7785 | 0.9939 |
| Akurasi Validation | 0.7683 | 0.9903 |
| Akurasi Testing | 0.7678 | 0.9903 |
| Loss Training | 0.4658 | 0.0170 |
| Loss Validation | 0.4878 | 0.0220 |
| Waktu Training | 39.88 detik | 259.79 detik |
| Jumlah Parameter | 157.345 | 2.259.265 |
| Risiko Overfitting | Rendah | Rendah |
| Kemudahan Implementasi | Sedang, karena arsitektur dibuat sendiri | Lebih mudah, karena fitur visual dasar sudah dipelajari pretrained model |
| Kesesuaian dengan Dataset | Cukup sesuai untuk eksperimen dasar, tetapi CIFAR-10 berukuran kecil dan beresolusi rendah | Sangat sesuai karena dataset Cats vs Dogs memiliki kemiripan dengan domain citra umum pada ImageNet |

## Visualisasi Hasil

### CNN from Scratch

**Grafik Akurasi**

![CNN Accuracy](results/cnn_accuracy.png)

**Grafik Loss**

![CNN Loss](results/cnn_loss.png)

**Confusion Matrix**

![CNN Confusion Matrix](results/cnn_confusion_matrix.png)

### Transfer Learning

**Grafik Akurasi**

![Transfer Learning Accuracy](results/transfer_learning_accuracy.png)

**Grafik Loss**

![Transfer Learning Loss](results/transfer_learning_loss.png)

**Confusion Matrix**

![Transfer Learning Confusion Matrix](results/transfer_learning_confusion_matrix.png)

## Analisis Singkat

Berdasarkan hasil eksperimen, model transfer learning berbasis MobileNetV2 menunjukkan performa yang jauh lebih tinggi dibandingkan CNN from scratch. Transfer learning memperoleh akurasi testing sebesar 0.9903, sedangkan CNN from scratch memperoleh akurasi testing sebesar 0.7678. Perbedaan ini menunjukkan bahwa pemanfaatan pretrained model mampu memberikan keuntungan signifikan dalam tugas klasifikasi citra dua kelas, terutama ketika data yang digunakan masih memiliki kemiripan dengan citra umum yang terdapat pada ImageNet.

Pada model CNN from scratch, akurasi training mencapai 0.7785 dan akurasi validation mencapai 0.7683. Selisih keduanya relatif kecil, sehingga model tidak menunjukkan gejala overfitting yang kuat. Namun, performanya masih terbatas karena model harus mempelajari fitur visual dari awal. Grafik akurasi juga memperlihatkan bahwa proses pembelajaran CNN berjalan lebih fluktuatif, terutama pada validation accuracy. Hal ini mengindikasikan bahwa model belum sepenuhnya stabil dalam mengenali pola citra cat dan dog.

Dari sisi loss, CNN from scratch memiliki training loss sebesar 0.4658 dan validation loss sebesar 0.4878. Nilai tersebut menunjukkan bahwa model masih memiliki kesalahan prediksi yang cukup besar. Fluktuasi pada validation loss juga memperlihatkan bahwa generalisasi model belum optimal. Confusion matrix CNN menunjukkan bahwa masih terdapat cukup banyak kesalahan klasifikasi, yaitu 239 citra cat diprediksi sebagai dog dan 179 citra dog diprediksi sebagai cat.

Sebaliknya, model transfer learning menunjukkan performa yang sangat stabil. Akurasi training mencapai 0.9939, validation accuracy mencapai 0.9903, dan testing accuracy juga mencapai 0.9903. Nilai training loss sebesar 0.0170 dan validation loss sebesar 0.0220 menunjukkan bahwa model memiliki tingkat kesalahan yang sangat rendah. Confusion matrix transfer learning juga memperkuat hasil tersebut, dengan hanya 19 citra cat salah diprediksi sebagai dog dan 15 citra dog salah diprediksi sebagai cat.

Meskipun transfer learning memiliki jumlah parameter yang jauh lebih besar, yaitu 2.259.265 parameter dibandingkan CNN from scratch yang hanya memiliki 157.345 parameter, performa yang dihasilkan jauh lebih baik. Namun, konsekuensinya adalah waktu training transfer learning lebih lama, yaitu 259.79 detik, sedangkan CNN from scratch hanya membutuhkan 39.88 detik. Dengan demikian, transfer learning lebih unggul dari sisi akurasi dan stabilitas, sementara CNN from scratch lebih ringan dari sisi waktu training dan jumlah parameter.

## Kesimpulan

Eksperimen ini menunjukkan bahwa transfer learning berbasis MobileNetV2 memberikan hasil yang lebih baik dibandingkan CNN from scratch dalam klasifikasi citra cat dan dog. Model transfer learning mampu mencapai akurasi testing sebesar 0.9903 dengan validation loss yang rendah, sehingga dapat dikatakan lebih stabil dan lebih efektif dalam melakukan generalisasi terhadap data baru.

CNN from scratch tetap dapat digunakan sebagai pendekatan dasar untuk memahami mekanisme kerja convolutional neural network. Namun, pada eksperimen ini performanya masih berada di bawah transfer learning karena model harus mempelajari seluruh fitur visual dari awal. Pendekatan ini lebih sesuai digunakan apabila tersedia dataset yang besar, domain citra sangat spesifik, dan sumber daya komputasi mencukupi.

Secara keseluruhan, transfer learning menjadi pendekatan yang lebih rasional untuk klasifikasi citra dua kelas pada dataset kecil hingga sedang, terutama ketika target klasifikasi masih memiliki kemiripan dengan data visual umum. CNN from scratch lebih tepat digunakan untuk eksperimen pembelajaran arsitektur dasar atau ketika peneliti membutuhkan kendali penuh terhadap rancangan model.

## File Penting

| File | Keterangan |
|---|---|
| `notebook/cnn_vs_transfer_learning.ipynb` | Notebook utama eksperimen |
| `report/laporan.pdf` | Laporan akhir proyek |
| `results/` | Folder hasil visualisasi dan tabel evaluasi |
| `link_dataset.txt` | Link sumber dataset |
| `requirements.txt` | Daftar library yang digunakan |
| `README.md` | Dokumentasi utama proyek |

## Author

Dibuat oleh:

**Fathan Rezah Ardhiansa**  
**432022611015**
