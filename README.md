# Semptom Verisiyle Bulaşıcı Hastalık Sınıflandırması

Hastanın bildirdiği semptomlardan bulaşıcı hastalığı tahmin eden bir makine öğrenmesi çalışması ve bilimsel raporu.

## Problem
Kullanılan açık veri setinde (12.091 kayıt, 16 hastalık, 116 semptom) semptomların büyük kısmı yalnızca tek bir hastalıkta görülüyordu. Bu yüzden modeller neredeyse kusursuz sonuç veriyordu (≈0,99 Macro-F1). Gerçek hastalar ise semptomlarını eksik bildirir ve başka nedenlere bağlı semptomlar da bildirir. Yani yüksek skor, modelin gerçek hayatta işe yarayacağı anlamına gelmiyordu.

## Yaklaşım
- **Veri temizliği:** Bozuk karakterler, tekrar eden kayıtlar ve başlıkla uyumsuz satırlar düzeltildi.
- **Sızıntısız sentetik veri:** Kayıtlar önce eğitim ve test olarak ayrıldı, sonra her kümede ayrı ayrı gerçekçi hastalar üretildi. Semptomların %40'ı bildirilmemiş sayıldı ve hasta başına ortalama 2 ilgisiz semptom eklendi.
- **8 model karşılaştırması:** Lojistik Regresyon, Bernoulli Naive Bayes, SVM, Random Forest, HistGradientBoosting, LightGBM, XGBoost ve CatBoost.
- **Optuna ile optimizasyon:** Aşırı öğrenmeyi cezalandıran bir hedef fonksiyonu kullanıldı.
- **Değerlendirme:** 5 katlı × 3 tekrarlı çapraz doğrulama yapıldı. Model, **test kümesine bakılmadan** seçildi.

## Sonuçlar
- Seçilen model (Bernoulli Naive Bayes) bağımsız testte **0,889 Macro-F1** ve **%86,3 doğruluk** verdi.
- LightGBM, XGBoost ve HistGradientBoosting'de **aşırı öğrenme** tespit edildi (eğitim–doğrulama farkı 0,08–0,14).
- Hataların %56'sı, benzer sindirim semptomlarına sahip **norovirüs ve şigelloz** arasında toplandı.
- Etiket permütasyon testi ve öğrenme eğrisi, modelin **ezberlemediğini** doğruladı.
- Eksik semptomlara karşı en dayanıklı model Bernoulli Naive Bayes oldu.

## Dosyalar
| Dosya | İçerik |
|---|---|
| `saglik_veri_analizi (4).ipynb` | Analiz ve model kodları (Google Colab) |
| `Saglik_Veri_Analizi_Raporu_v2.pdf` | Bilimsel rapor |
| `Saglik_Veri_Analizi_Grafik_Aciklamali.pptx` | Grafikli açıklama sunumu |
| `health_dataset_1.csv` | Veri seti |

## Veri kaynağı
Ashariana, A. (2021). *Infectious disease dataset* (v1). Zenodo. https://doi.org/10.5281/zenodo.13338116 — CC BY 4.0

## Kullanılan teknolojiler
Python · pandas · scikit-learn · LightGBM · XGBoost · CatBoost · Optuna · SHAP · Google Colab

## Not
Sentetik veri basit bir olasılık modeliyle üretilmiştir. Sonuçlar gerçek klinik verilere doğrudan genellenemez ve model tanı amacıyla kullanılmamalıdır.
