# GSÜ-SİM | DÉCLIC 26' — Yemekhane Talep Tahmin Modeli

Galatasaray Üniversitesi yemekhanesinin **7–11 Aralık 2026** haftasındaki günlük toplam öğün talebini tahmin etmek için geliştirilmiş, veri sızıntısına (data leakage) karşı korumalı uçtan uca tahminleme projesi.

---

## Proje Yapısı

```text
GSU_Declic26_Yemekhane_Tahmin/
├── Data/
│   ├── yemekhane_kapi_gunluk_2023_2026.xlsx   # yarışma verisi, depoya eklenmedi
│   ├── personel_yemekhanesi_gunluk_2023_2026.xlsx   # yarışma verisi, depoya eklenmedi
│   ├── akademik_takvim_ve_tatiller_2023_2026.xlsx   # yarışma verisi, depoya eklenmedi
│   ├── yemek_menusu_2023_2026.xlsx   # yarışma verisi, depoya eklenmedi
│   ├── yemekhane_kapi_haftalik_2023_2026.xlsx   # yarışma verisi, depoya eklenmedi
│   ├── aralik_2026_menu_dis_veri.csv          # Dış veri: 7-11 Aralık resmi menüsü
│   └── hava_durumu_cache.csv                  # Dış veri: Open-Meteo hava & biyometeoroloji
├── outputs/
│   ├── tahminler_7_11_aralik.csv              # Final 5 günlük tahmin çıktısı
│   └── haftalik_accuracy_ve_rmse_v7.png       # Walk-Forward performans grafiği
├── main.ipynb                                 # Walk-Forward doğrulama, raporlama ve grafikler
├── prod.ipynb                                 # Yalnızca final tahmin üreten üretim kodu
├── requirements.txt                           # Gerekli Python kütüphaneleri
└── README.md
```

---

## Veri Notu

Modelin **ana verisi, yarışma organizasyonunun sağladığı** yemekhane verileridir: turnike/kapı girişleri (günlük ve haftalık), personel yemekhanesi sayıları, 2023-2026 yemek menüsü ve akademik takvim. Bu dosyalar yarışma verisi olduğu için bu depoya **eklenmemiştir** (yukarıdaki ağaçta işaretli).

Depoda yalnızca ek olarak kullandığım iki açık kaynak dış veri dosyası (Open-Meteo hava durumu ve resmî Aralık menüsü) ile çıktılar bulunur. Bu nedenle `main.ipynb` ve `prod.ipynb`, işaretli dosyalar `Data/` klasörüne konmadan çalışmaz. Kod, yöntem ve sonuçlar (notebook çıktıları, grafik) yine de incelenebilir.

---

## Kurulum ve Çalıştırma

### 1. Bağımlılıkların Kurulumu
```bash
pip install -r requirements.txt
```

### 2. Çalıştırma
* **Doğrulama ve Performans Raporu (`main.ipynb`):** Dosyayı açıp **Run All** yapın. 2026 Güz dönemi (9 hafta / 41 iş günü) için 24 gün boşluklu Walk-Forward doğrulama sonuçlarını, grafiği (`outputs/haftalik_accuracy_ve_rmse_v7.png`) ve final tahminleri üretir.
* **Üretim / Final Tahmin (`prod.ipynb`):** Doğrulama yükü olmadan tüm temiz geçmiş veriyle (`2023-09` – `2026-11-13`) final V7 modellerini eğitir ve `outputs/tahminler_7_11_aralik.csv` dosyasını oluşturur.

---

## Metodoloji ve Model Mimarisi (V7)

### Veri Temizleme
* Hafta sonları, resmi tatiller, arefeler ve turnike/kart sistemi kesintisi (`VeriUyarisi`) bulunan günler eğitim setinden çıkarılmıştır.
* 13 Kasım 2026 ile 7 Aralık 2026 arasındaki **24 günlük kör nokta (forecast gap)** göz önüne alınarak tüm gecikmeli (lag) özellikler en az **28 gün geriden** hesaplanmış, sıfır veri sızıntısı garanti altına alınmıştır.

### Özellik Mühendisliği (Feature Engineering)
* **Menü NLP:** Öğle ve akşam menülerinden et/köfte, tavuk, balık, fast-food, sebze/baklagil ve popüler tatlı kategorileri çıkarılmıştır.
* **Akademik Takvim & Ritim:** Dönem haftası, vize dönemi, vize sonrası toparlanma, tatil öncesi/sonrası ve köprü hafta etkileri modellenmiştir.
* **Turnike & Davranışsal Göstergeler:** 28+ gün gecikmeli tekil kişi yoğunluğu, öğle dönüşüm oranı, akşam kalma oranı ve haftalık düzenli öğrenci (4+ gün) çekirdek oranı kullanılmıştır.
* **Biyometeoroloji & Gün Işığı:** Ortaköy kampüsü için günlük sıcaklık, yağış ve rüzgara ek olarak **hissedilen sıcaklık**, **güneşlenme süresi** ve **gün ışığı süresi** eklenmiştir.
* **Makroekonomik Fiyat Cazibesi:** Dışarıda yemek maliyetleri ile yemekhane ücreti arasındaki makası yansıtmak için 1 ay gecikmeli **TÜİK Lokanta ve Konaklama TÜFE Endeksi** ve bunun GSÜ yemekhane ücretine oranı modele dahil edilmiştir.

### Model Mimarisi
Gün sonu toplam talebi doğrudan tahmin etmek yerine 3 ayrı alt bileşen (**Öğrenci Öğle**, **Öğrenci Akşam**, **Personel Öğle**) ayrı ayrı modellenip toplanmıştır. Her alt bileşen için **%50 – %50 Hibrit Ensemble** kullanılmıştır:
1. **Standart Ölçek:** LightGBM + Ridge Regresyon *(zirve günlerini ve doğrusal seviye etkilerini yakalamak için)*
2. **Logaritmik Ölçek (`log1p`):** LightGBM + Huber Regresyon *(uç değerlere dirençli, oransal/çarpımsal düşüşleri yakalamak için)*

---

## Doğrulama Sonuçları (2026 Güz — 24 Gün Boşluklu Walk-Forward)

| Metrik | V7 Performansı |
| :--- | :---: |
| **Genel RMSE (n=41 iş günü)** | **147.93** |
| **Genel MAE** | **115.21** |
| **Kümülatif Accuracy** | **%91.14** |
| **En Güncel Hafta RMSE (9–13 Kasım)** | **51.3** |
| **En Güncel Hafta Accuracy (9–13 Kasım)** | **%95.22** |

---

## Kullanılan Açık Kaynak Dış Veriler

1. **7–11 Aralık 2026 Yemek Menüsü (`Data/aralik_2026_menu_dis_veri.csv`):** Galatasaray Üniversitesi resmi web sitesi yemekhane menüsü sayfasından alınmıştır.
2. **Hava Durumu, Biyometeoroloji ve Gün Işığı (`Data/hava_durumu_cache.csv`):** [Open-Meteo](https://open-meteo.com/) Archive & Forecast API üzerinden Ortaköy Kampüsü koordinatları (`41.047°N, 29.025°E`) için çekilmiştir.
3. **TÜİK Lokanta ve Konaklama TÜFE Endeksi (`2025=100`):** Türkiye İstatistik Kurumu (TÜİK) aylık Tüketici Fiyat Endeksi bültenlerinden sızıntısız (1 ay gecikmeli) olarak derlenmiştir.