# 🐶🐱 Cats vs Dogs – Derin Öğrenme Projesi

## 1️⃣ Geliştirme Ortamı (Kaggle & GitHub & README.md)
- Proje Kaggle Notebook üzerinde yapıldı.
- Kod, veri önişleme ve model eğitim adımları Kaggle üzerinde çalışıyor.
- GitHub deposunda bu README dosyası var.
- Kaggle notebook linki: [Cats vs Dogs Notebook](https://www.kaggle.com/code/esilaysar1/catsadogss)

---

## 2️⃣ Veri Önişleme
- **Veri seti:** [Dogs vs Cats Dataset](https://www.kaggle.com/c/dogs-vs-cats)
- **Boyut:** 25.000 eğitim, 12.500 test görseli
- Görseller yeniden boyutlandırıldı (ör: 128x128).
- Train/Validation/Test olarak ayrıldı.
- **Data Augmentation uygulandı:**
  - Döndürme (rotation)
  - Çevirme (flip)
  - Yakınlaştırma (zoom)
  - Renk değiştirme (color jitter)
- Veri görselleştirmeleri matplotlib ile yapıldı.

---

## 3️⃣ Modelin Eğitilmesi
CNN tabanlı bir model kuruldu. Katmanlar:
- Convolutional Layer + ReLU
- Pooling Layer
- Dropout
- Dense (Fully Connected)
- Çıkışta Softmax / Sigmoid

Ekstra: Transfer Learning (örneğin VGG16) de denendi.

---

## 4️⃣ Modelin Değerlendirilmesi
- **Accuracy ve Loss grafikleri:** Eğitim ve doğrulama için epoch bazında çizildi.
- **Confusion Matrix:** Hangi sınıfta hata yaptığı gösterildi.
- **Classification Report:** Precision, Recall, F1-score değerleri eklendi.
- **Grad-CAM görselleştirmesi:** Modelin görselin hangi kısmına baktığı gösterildi.

---

## 5️⃣ Hiperparametre Optimizasyonu
- Denenen parametreler:
  - Katman sayısı
  - Filtre sayısı
  - Kernel boyutları
  - Dropout oranı
  - Learning Rate
  - Batch size
  - Optimizer seçimi (Adam, SGD, vb.)
- Overfitting’i önlemek için Dropout ve Regularization kullanıldı.
- Sonuçlar grafiklerle karşılaştırıldı.

---

## ✅ Sonuç
- Model kedi ve köpekleri ayırmada yüksek doğruluk elde etti.
- Data augmentation başarımı artırdı.
- Grad-CAM ile modelin görsele doğru odaklandığı gözlemlendi.

👉 **Kaggle Notebook:** [Cats vs Dogs Notebook](https://www.kaggle.com/code/esilaysar1/catsadogss)
