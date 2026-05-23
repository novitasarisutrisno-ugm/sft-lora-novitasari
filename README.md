# SFT LoRA Bahasa Daerah Indonesia

Repositori ini berisi eksperimen **Supervised Fine-Tuning (SFT)** pada small language model menggunakan **LoRA** untuk kasus bahasa daerah Indonesia.

## Ringkasan Eksperimen

- **Base model**: `HuggingFaceTB/SmolLM2-360M`
- **Dataset**: `indonlp/NusaX-MT`, konfigurasi `ind-jav`
- **Jumlah data**: 500 contoh
- **Split data**: 450 train dan 50 eval
- **Metode fine-tuning**: LoRA / PEFT
- **Target modules**: `q_proj`, `k_proj`, `v_proj`, `o_proj`
- **Parameter dilatih**: 1.638.400 parameter atau sekitar 0,45% dari total parameter
- **Train loss akhir**: 2,9766
- **Total step**: 112

## Struktur Repositori

```text
sft-lora-novitasari/
├── README.md
├── vita_lora_sft.ipynb
├── laporan_jawaban.md
├── requirements.txt
├── data/
│   └── README.md
└── results/
    ├── training_curve.png
    └── before_after.md
```

## Cara Menjalankan

1. https://colab.research.google.com/drive/1gwgAplkf27_tghFjp-0fq_nsmTSIw5Yr

## Catatan Keamanan

Notebook yang disiapkan untuk GitHub sudah dibersihkan dari token HuggingFace pribadi. Jika model membutuhkan token, simpan token melalui environment variable:

```bash
export HF_TOKEN="hf_xxx"
```

Notebook tidak mengunggah bobot full model ke GitHub. Jika ingin berbagi model, unggah hanya adapter LoRA atau gunakan HuggingFace Hub.

## Hasil Utama

Lihat:

- `results/training_curve.png` untuk grafik training loss.
- `results/before_after.md` untuk perbandingan respons base model dan fine-tuned model.
- `laporan_jawaban.md` untuk jawaban analisis tugas.
