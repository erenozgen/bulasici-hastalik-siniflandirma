# Semptom Verisiyle Bulaşıcı Hastalık Sınıflandırması

Hastanın bildirdiği semptomlardan bulaşıcı hastalığı tahmin eden bir makine öğrenmesi çalışması ve bilimsel raporu.

## Problem
Kullanılan açık veri seti (12 bin kayıt, 16 hastalık) modeller için gerçek dışı derecede kolaydı: neredeyse her model ≈0,99 skor alıyordu. Gerçek hastalar ise semptomlarını eksik veya hatalı bildirebilir. Bu yüzden yüksek skor, modelin gerçek hayatta işe yarayacağı anlamına gelmiyordu.

## Yaklaşım
- Veri temizliği ve keşifsel veri analizi
- Eksik ve gürültülü semptomlara sahip **gerçekçi sentetik hastalar** üretildi
- **8 model**, Optuna ile hiperparametre optimizasyonu yapılarak **tekrarlı çapraz doğrulamayla** karşılaştırıldı
- Seçilen model, hiç görmediği **bağımsız test setinde** bir kez değerlendirildi

## Sonuç
- Seçilen model (Bernoulli Naive Bayes): **0,889 Macro-F1**, **%86,3 doğruluk**
- LightGBM ve XGBoost modellerinin **aşırı öğrendiği** tespit edildi

## Dosyalar
- `saglik_veri_analizi.ipynb` — analiz ve model kodları
- `Saglik_Veri_Analizi_Raporu_v2.pdf` — bilimsel rapor
- `health_dataset_1.csv` — veri seti

## Veri kaynağı
[Zenodo — Record 13338116](https://zenodo.org/records/13338116)

## Kullanılan teknolojiler
Python · pandas · scikit-learn · LightGBM · XGBoost · CatBoost · Optuna · Jupyter Notebook
