# Word2vec Architecture in Sentiment Classification of Fuel Price Increase Using CNN-BiLSTM

[cite_start]Repository ini berisi implementasi riset analisis sentimen mengenai kenaikan harga BBM di Indonesia menggunakan data Twitter. [cite_start]Fokus utama penelitian ini adalah mengevaluasi performa arsitektur **Word2vec** (CBOW vs Skip-gram) dengan berbagai dimensi vektor dalam model hybrid **CNN-BiLSTM**[cite: 510].

## 📊 Ringkasan Riset
[cite_start]Penelitian ini memproses **19.843 dataset** tweet yang dikumpulkan melalui Twitter API dengan kata kunci "BBM naik"[cite: 606, 768]. [cite_start]Data diklasifikasikan ke dalam tiga label: Positif (6.406), Netral (6.238), dan Negatif (6.840)[cite: 768, 769].

## [cite_start]🛠️ Alur Metodologi [cite: 587]
1. [cite_start]**Data Collection:** Crawling data Twitter menggunakan API Key[cite: 605, 606].
2. [cite_start]**Text Preprocessing:** Cleaning, Case Folding, Tokenizing, Normalization (KBBI), Stopwords Removal (Sastrawi), dan Stemming [cite: 624-636].
3. [cite_start]**Word Embedding:** Pre-trained Word2vec menggunakan korpus Wikipedia Indonesia (2021)[cite: 641, 642].
4. [cite_start]**Classification:** Model hybrid CNN untuk ekstraksi fitur spasial dan BiLSTM untuk pembelajaran urutan dua arah (forward & backward)[cite: 688, 691].

## [cite_start]📈 Hasil Eksperimen [cite: 806]
[cite_start]Pengujian dilakukan pada dimensi vektor 100, 200, dan 300 untuk kedua arsitektur Word2vec[cite: 678]. [cite_start]Arsitektur **CBOW dengan 300 dimensi** terbukti memberikan performa paling unggul[cite: 511, 864].

| Arsitektur | Dimensi | Akurasi | Recall | Precision | F1-Score |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CBOW** | **300** | **87%** | **87%** | **89%** | **88%** |
| CBOW | 200 | 84% | 84% | 85% | 84% |
| Skip-gram | 200 | 83% | 93% | 90% | 85% |
| Skip-gram | 300 | 80% | 95% | 92% | 80% |

## [cite_start]🧪 Parameter Model [cite: 787, 802]
* **Epochs:** 10
* **CNN Output Shape:** (None, 64, 64)
* **BiLSTM Output Shape:** (None, 256)
* **Activation Function:** Softmax
* **Optimizer:** [Sesuaikan dengan kodinganmu, misal: Adam/SGD]

## 📖 Publikasi
Livia Naura Aqilla, Yuliant Sibaroni, Sri Suryani Prasetiyowati. **"Word2vec Architecture in Sentiment Classification of Fuel Price Increase Using CNN-BILSTM Method"**. [cite_start]*Sinkron: Jurnal dan Penelitian Teknik Informatika*, Vol 7, No 3, Juli 2023[cite: 500, 504].
DOI: [10.33395/sinkron.v8i3.12639](https://doi.org/10.33395/sinkron.v8i3.12639)
