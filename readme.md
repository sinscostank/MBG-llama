# 🍱 MBG-AI: Smart Nutrition Menu Generator

Aplikasi berbasis AI untuk merancang menu **Makan Bergizi Gratis (MBG)** secara otomatis sesuai standar gizi Kemenkes Indonesia dan anggaran daerah.

Dikembangkan oleh: **Affa Ndaru Rabbany Wijaya**

## 📸 Gallery & Demo Output
Berikut adalah tampilan aplikasi saat dijalankan menggunakan *Local Logic* (Llama 3.1):

### 1. Menu SD (Sekolah Dasar)
*Fokus: Tekstur lembut & Kalsium untuk pertumbuhan tulang.*
![Menu SD 1](screenshots/mbg_sd_1.png)
![Menu SD 2](screenshots/mbg_sd_2.png)

### 2. Menu SMP (Sekolah Menengah Pertama)
*Fokus: Mencegah Anemia (Zat Besi) & Hormonal.*
![Menu SMP](screenshots/mbg_smp.png)

### 3. Menu SMA (Sekolah Menengah Atas)
*Fokus: Energi tinggi & Porsi besar.*
![Menu SMA](screenshots/mbg_sma.png)

## 🚀 Fitur Utama
* **Precision Nutrition:** Menghitung Kalori, Protein, dan Mikronutrien (Zat Besi, Vit C, Vit A) secara real-time.
* **Local Wisdom:** Memprioritaskan bahan pangan lokal (Kearifan Lokal) dan resep Nusantara.
* **Food Safety Guard:** Sistem filter otomatis untuk mencegah bahan berisiko (misal: kerang bermerkuri/timbal).
* **Dynamic Pricing:** Menyesuaikan menu dengan budget per porsi (misal: Rp 15.000).

## 🛠️ Tech Stack
* **Bahasa:** Python
* **Framework:** Streamlit
* **AI Model:** Llama 3.1 (Local LLM via Ollama)
* **Orchestration:** LangChain
* **Data Processing:** `pdfplumber` (untuk ekstraksi data TKPI Kemenkes RI)

## 🧠 Cara Kerja (Logic Flow)
1.  **Ingestion:** Aplikasi membaca file PDF Tabel Komposisi Pangan Indonesia (TKPI).
2.  **Parsing:** Menggunakan Regex untuk mengekstrak data makro & mikro nutrien dari 800+ bahan makanan.
3.  **Reasoning:** Llama 3.1 bertindak sebagai "Ahli Gizi" & "Chef" untuk meracik menu.
4.  **Safety Check:** Memastikan tidak ada bahan terlarang masuk ke rekomendasi.

## ⚠️ Disclaimer
Repository ini hanya berisi **User Interface (Frontend)** dan dokumentasi konsep. Source code logika inti (*Prompt Engineering* dan *Data Pipeline*) tidak dipublikasikan untuk alasan perlindungan Kekayaan Intelektual (IP).

---
*Project ini dikembangkan sebagai bagian dari riset implementasi AI untuk program sosial.*