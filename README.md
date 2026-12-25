# 🧠 Mental Sağlık Geçmişi Tahminleme (2025)

> Bu proje, 3 kişilik bir ekip tarafından okul kapsamında hazırlanmış bir **grup çalışmasıdır**.

## 🎯 Amaç

Bireylerin yaşam tarzı, demografik bilgileri ve iş durumlarına dayanarak geçmişte ruhsal bir rahatsızlık yaşayıp yaşamadıklarını (`History of Mental Illness`) tahmin etmek.

## 📊 Veri Seti

- **Kaynak:** [Depression Dataset – Anthony Therrien (Kaggle)](https://www.kaggle.com/datasets/anthonytherrien/depression-dataset)
- **Lisans:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Boyut:** 413.768 kayıt, 16 sütun, eksik değer yok
- **Hedef dağılımı:** %69,6 "Yok", %30,4 "Var"
- **Not:** Veri seti sentetiktir, gerçek kişilere ait değildir.

Notebook'u çalıştırmak için `depression_data.csv.zip` dosyasını açıp `depression_data.csv` dosyasını `Mental_Saglik_Tahmini_Analiz.ipynb` ile aynı klasöre koyun.

## 🛠️ Metodoloji

- **Modeller:** Random Forest, KNN ve Lojistik Regresyon
- **Ön işleme:** Label Encoding, StandardScaler ve yeni özellikler (yaş grubu, gelir grubu, bileşik risk skoru, yaşam tarzı skoru)
- **Veri bölme:** %80 eğitim, %20 test (stratified)
- **Model ayarı:** 5 katlı çapraz doğrulama ile GridSearchCV
- **Metrikler:** Accuracy, Recall, F1 ve AUC

## 🏆 Sonuçlar (Test Verisi)

| Model | Accuracy | Recall | F1 | AUC |
|---|---|---|---|---|
| Random Forest | %59,1 | %51,6 | 0,434 | **0,597** |
| Lojistik Regresyon | %59,2 | %51,5 | 0,434 | 0,590 |
| KNN (k=3) | %62,0 | %25,3 | 0,288 | 0,528 |

- En yüksek AUC değerine Random Forest ulaşmıştır.
- KNN en yüksek doğruluğa sahip görünse de pozitif vakaların yalnızca %25,3'ünü yakalamıştır.
- Verinin %69,6'sı "Yok" sınıfında olduğu için doğruluk tek başına yeterli bir ölçüt değildir. Modellerin ayırt etme gücü sınırlıdır.

## 🔍 Önemli Bulgular

- **En güçlü göstergeler:** Random Forest modelinde en belirleyici değişkenler Gelir (Income) ve İstihdam Durumu (Employment Status) olmuştur.
- **Yaşam tarzı etkisi:** Uyku düzeni ve fiziksel aktivite verilerinin model üzerindeki etkisi düşük çıkmıştır.

## ⚠️ Sınırlamalar

Veri sentetik olduğu ve model performansı sınırlı kaldığı için sonuçlar klinik amaçla kullanılamaz. Proje eğitim amaçlıdır.

## 🚀 Gelecek Önerileri

- **IoT entegrasyonu:** Modelin akıllı saat verileriyle (gerçek zamanlı uyku ve hareket) beslenmesi.
- **Mobil sağlık asistanı:** Kullanıcıya özel "Mental Hava Durumu" tahmini yapan bir uygulama geliştirilmesi.

## 📁 Dosyalar

- `Mental_Saglik_Tahmini_Analiz.ipynb`: Veri analizi ve modelleme kodu
- `depression_data.csv.zip`: Veri seti
- `Mental_Saglik_Tahmini_Sunum.pdf`: Proje sunumu
