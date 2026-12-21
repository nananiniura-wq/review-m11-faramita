# Review Paper dan GitHub: Analisis sentimen Penanganan Covid-19 Dengan Support Vector Machine: Evaluasi Leksikon dan Metode Ekstraksi Fitur



**Nama:** Faramita Dwitama  
**NPM:** 1052600058
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Penelitian ini membahas analisis sentimen masyarakat terhadap penengana COVID-19 oleh pemerintah Indonesia berdasarkan percakapana dimedia sosial Twitter. 
Permasalahan utamanya adalah banyaknya opini masyarakat  di media sosial yang sulit dianalisis secara manual serta ingin mengetahui penggunaan kamus sentimen bahasa Indonesia dan metode ekstraksi fitur menggunakan algoritma Support Vector Machine (SVM).

**Jenis data:** menggunakan data teks, kumpulan cuitan Twitter Berbahasa Indonesia yang membahas penangan COVID-19 oleh pemerintah Indonesia. 

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Analisis Sentimen Penanganan COVID-19 dengan Support Vector Machine: Evaluasi Leksikon dan Metode Ekstraksi Fitur |
| **Penulis & tahun** | Wildan F. Abdullah, Agzytia Premana, dan R. M. Herdian Bhakti (2021) |
| **Jurnal / konferensi** | Jurnal Ilmiah Intech : Information Technology Journal of UMUS |
| **DOI / link paper** | https://doi.org/10.46772/intech.v3i02.556 |
| **Repositori GitHub** | https://github.com/onpilot/sentimen-bahasa |

## 3. Metode

Paper ini memakai **Machine Learning** dengan algoritma Support Vector Machine (SVM). Dengan tiga komponen metode yang dibandingkan yaitu Leksikon sentimen, metode ekstraksi fitur serta algoritma klasifikasi untuk menentukan apakah cuitan termasuk sentimen postif atau negatif.

## 4. Alur Proses

1. **Data:** dataset menggunakan 2.269 cuitan Twitter berbahasa Indonesia yang membahas penangan COVID-19.
2. **Pra-pemrosesan:** Membersihkan data, normalisasi tagar, koreksi kata, case folding, tokenisasi, koreksi slang, penghapusan stopword dan hapus data duplikat.
3. **Pemodelan:** Data dibagi menjadi 70% data latih dan 30% data uji. selanjutnya algoritma SVM dengan kernel linier digunakan untuk mengklasifikasikan sentimen positif dan negatif..
4. **Evaluasi:** menunjukkan bahwa TF-IDF merupakan ekstraksi fitur paling baik.
Akurasi tertinggi 79,52%.
## 5. Kelebihan

- Membandingkan beberapa metode, penerapan 5-Fold Cross validation dan SMOTE membantu  peneliti mengevaluasi perfoma model dengan lebih terstruktur dan menggunakan data dari permasalahan nyata.

## 6. Keterbatasan

- setelah preprocessing data yang digunakan hanya 1.660 cuitan, sehingga belum tentu dapat mewakili.
- Hanya menggunakan dua kelas sentimen yaitu positif dan negatif, sehingga opini netral tidak dianalisis. 

## 7. Insight

menurut saya keberhasilan klasifikasi sentimen tidak hanya ditentukan oleh algoritma Machine Learning yang digunakan , tetapi juga dipengaruhi oleh kualitas pre processing, pelabelan data dan pemilihan metode ekstraksi fitur.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:**  di Google Colab.
<img width="368" height="263" alt="image" src="https://github.com/user-attachments/assets/a1ca334a-5bf0-4e48-8bd4-d2c26c33ac7d" />


*(Di sini mahasiswa menempelkan screenshot hasil, misalnya grafik akurasi atau contoh prediksi.)*

Contoh jika error:
> Muncul `ModuleNotFoundError: No module named 'tensorflow_datasets'`. Saya menambahkan sel `!pip install tensorflow-datasets`, lalu menjalankan ulang notebook dari atas. Setelah itu notebook berjalan.

## 9. Sumber

1. Abdillah, W. F., Premana, A., & Bhakti, R. M. H. (2021). Analisis sentimen penanganan COVID-19 dengan Support Vector Machine: Evaluasi leksikon dan metode ekstraksi fitur. Jurnal Ilmiah Intech: Information Technology Journal of UMUS, 3(2), 160–170.http://jurnal.umus.ac.id/index.php/intech
2. Repositori PlantVillage Dataset: https://github.com/onpilot/sentimen-bahasa/tree/master/dataset/txt
