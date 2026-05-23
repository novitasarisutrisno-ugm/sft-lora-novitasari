# Perbandingan Respons Base Model vs Fine-Tuned Model

Model dasar: `HuggingFaceTB/SmolLM2-360M`  
Dataset: `indonlp/NusaX-MT`, konfigurasi `ind-jav`, subset 500 data, split 450 train dan 50 eval.

| No | Prompt Uji | Respons Base Model | Respons Fine-Tuned | Analisis Singkat |
|---:|---|---|---|---|
| 1 | Tuliskan dalam bahasa Indonesia. Kula sampun sinau. | Tidak bermaksud luar biasa kalau hanya menjadi sebuah kotak permainan tawang. Bagaimana pengeluaran banyak yang memungkinkan mengenai keadaan?... | Tuan gatalan ng buko. Sangguru, nakatamu maka lang kaya... | Base model tidak memahami tugas terjemahan dan menghasilkan teks acak. Fine-tuned mulai menghasilkan pola bahasa daerah, tetapi belum menjawab benar dan masih repetitif. |
| 2 | Tuliskan dalam bahasa Indonesia. Toya kulah sampun kebak. | Batang tukang nabak eka. Batang nabak sekap... | The story is about a little boy who falls in love with an old man... | Keduanya belum berhasil. Fine-tuned masih terseret ke pola naratif bahasa Inggris, menunjukkan SFT belum cukup kuat untuk generalisasi prompt ini. |
| 3 | Sebutno 5 kewan sikil papat. | Gereja, sekolah, komunikasi... | Bangku kuwa, kumakana sahukan pamungkay... | Base model gagal mengikuti instruksi daftar. Fine-tuned belum stabil dan menghasilkan campuran token yang tidak relevan. Ini menunjukkan masih perlu data instruksi Jawa yang lebih relevan dan evaluasi loss masking. |

## Catatan Umum
Fine-tuning LoRA berhasil dilakukan secara teknis, tetapi kualitas respons belum memuaskan. Perubahan yang paling tampak adalah model mulai terpengaruh pola bahasa/dataset regional, namun belum cukup memahami instruksi. Dugaan penyebab: jumlah data kecil, task distribution dataset kurang sesuai dengan prompt evaluasi, base model kecil, dan pelatihan dilakukan pada CPU sehingga konfigurasi eksperimen terbatas.
