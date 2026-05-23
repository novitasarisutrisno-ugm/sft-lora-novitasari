# Laporan Singkat Analisis SFT LoRA Bahasa Daerah

## 1. Persentase parameter yang dilatih dengan LoRA

Berdasarkan output notebook pada bagian konfigurasi LoRA, jumlah parameter yang dilatih adalah **1.638.400 parameter** dari total **363.459.520 parameter**. Dengan demikian persentase parameter yang dilatih adalah:

```text
(1.638.400 / 363.459.520) x 100% = 0,45%
```

Artinya, hanya sekitar **0,45%** parameter model yang diperbarui, sedangkan **99,55%** parameter base model tetap dibekukan. Dampaknya, proses fine-tuning menjadi jauh lebih hemat memori dan lebih ringan dibanding full fine-tuning.

## 2. Mmodel gagal mengikuti instruksi?

Base model dilatih menggunakan objective **next-token prediction**, yaitu meminimalkan cross-entropy loss untuk memprediksi token berikutnya berdasarkan konteks sebelumnya. Secara konseptual, objective pre-training adalah:

```text
L = - sum_t log P(x_t | x_<t)
```

Fungsi loss tersebut membuat model belajar melanjutkan teks yang paling mungkin, bukan belajar memahami perintah dan memberikan jawaban sebagai asisten. Karena itu, ketika diberi prompt berbentuk instruksi, base model cenderung:

1. melanjutkan prompt seolah-olah prompt adalah bagian dari teks biasa;
2. menghasilkan teks yang tampak lancar tetapi tidak relevan;
3. tidak konsisten mengikuti format instruksi-respons;
4. tidak memahami bahwa bagian setelah instruksi harus menjadi jawaban yang tepat.

SFT memperbaiki hal ini dengan melatih model pada pasangan instruksi dan respons sehingga loss diarahkan untuk membuat respons asisten yang sesuai dengan instruksi.

## 3. Perbandingan respons sebelum dan sesudah fine-tuning

|  No | Prompt                                                    | Sebelum Fine-Tuning                                      | Sesudah Fine-Tuning                                                      | Perubahan yang Diamati                                                           |
| --: | --------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
|   1 | Tuliskan dalam bahasa Indonesia. Kula sampun sinau.       | Respons tidak relevan dan berupa kalimat Indonesia acak. | Respons berubah menjadi campuran bahasa daerah tetapi masih tidak tepat. | Ada perubahan distribusi bahasa, tetapi belum mampu menerjemahkan dengan benar.  |
|   2 | Tuliskan dalam bahasa Indonesia. Toya kulah sampun kebak. | Menghasilkan repetisi kata tidak bermakna.               | Menghasilkan narasi bahasa Inggris yang tidak menjawab instruksi.        | Fine-tuning belum stabil untuk prompt terjemahan balik.                          |
|   3 | Sebutno 5 kewan sikil papat.                              | Menghasilkan daftar kata acak, bukan nama hewan.         | Menghasilkan teks campuran yang masih tidak relevan.                     | Model belum menguasai instruksi Jawa terbuka; perlu data instruksi lebih sesuai. |

Secara umum, respons fine-tuned menunjukkan perubahan pola token dibanding base model, tetapi kualitas instruksionalnya belum baik. Ini menunjukkan bahwa fine-tuning teknis berhasil, namun kualitas hasil masih perlu ditingkatkan.

## 4. Tanda-tanda overfitting?

Dari notebook, train loss akhir tercatat **2,9766** setelah **112 step**. Grafik training curve digunakan untuk melihat apakah loss menurun atau justru berfluktuasi ekstrem. Namun, overfitting tidak dapat disimpulkan kuat hanya dari training loss.

Tanda overfitting yang idealnya dicari adalah:

1. training loss terus turun, tetapi val/validation loss naik;
2. jarak training loss dan eval loss semakin besar;
3. respons model menjadi terlalu meniru pola dataset, repetitif, dan gagal pada prompt baru.

Pada eksperimen ini, ada indikasi kualitatif bahwa model belum generalisasi dengan baik karena respons fine-tuned masih repetitif dan tidak relevan. Namun, itu lebih kuat menunjukkan **underfitting atau data/task mismatch** dibanding overfitting murni, karena model belum benar-benar menguasai instruksi. Untuk deteksi yang lebih kuat, training loss dan eval loss perlu diplot bersamaan.

## 5. Tantangan terbesar membuat dataset bahasa daerah sendiri

Tantangan terbesar adalah memastikan **kualitas, konsistensi, dan keaslian bahasa daerah**. Bahasa daerah sering memiliki variasi dialek, tingkat tutur, ejaan tidak baku, dan campuran bahasa Indonesia. Tantangan utama meliputi:

1. menentukan standar ejaan yang konsisten;
2. memastikan terjemahan benar secara makna, bukan hanya literal;
3. menjaga konteks budaya agar tidak keliru;
4. menghindari data yang terlalu sedikit atau terlalu seragam;
5. memvalidasi data dengan penutur asli;
6. memastikan data tidak mengandung informasi sensitif atau menyinggung pihak tertentu.

Pelajaran utamanya adalah kualitas data lebih penting daripada sekadar jumlah data. Untuk low-resource language, dataset kecil tetapi valid, beragam, dan diverifikasi penutur asli akan lebih bernilai daripada dataset besar tetapi bising.

## 6. Rekomendasi perbaikan eksperimen

1. Tambahkan dataset instruksi yang benar-benar sesuai dengan bahasa target dan jenis prompt evaluasi.
2. Gunakan minimal 1.000 sampai 2.000 contoh berkualitas.
3. Plot training loss dan eval loss dalam satu grafik.
4. Gunakan prompt evaluasi yang tidak ada di data training tetapi masih satu distribusi tugas.
5. Pertimbangkan model base yang lebih kuat atau pelatihan GPU agar eksperimen dapat dijalankan lebih lama.
