# Data

Eksperimen ini menggunakan dataset dari HuggingFace:

- Dataset: `indonlp/NusaX-MT`
- Konfigurasi: `ind-jav`
- Split: `train`
- Subset: 500 contoh

Dataset tidak disimpan penuh di repositori karena dapat dimuat langsung melalui library `datasets`.

Contoh format data setelah dikonversi:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "Terjemahkan kalimat berikut dari bahasa Indonesia ke bahasa Jawa: Saya sudah belajar."
    },
    {
      "role": "assistant",
      "content": "Kula sampun sinau."
    }
  ]
}
```
