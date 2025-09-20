# 🐶 Akıllı Köpek Ses Tespiti / Smart Dog Voice Recognition

Bu proje, sesli komutlarla kontrol edilen **akıllı köpek robotu** geliştirmeyi amaçlamaktadır.  
The goal is to build a smart dog robot that recognizes specific commands from only predefined voices.

## 🎯 Amaç / Objective
- Köpek robotun yalnızca belirlenen 4 kişinin sesine tepki vermesi.  
- 5 komutun (Dur, Düz Devam Et, Sağ Dön, Sola Dön, Geri Dön) doğru algılanması.  
- Python → Arduino seri bağlantısı ile komutların fiziksel harekete dönüşmesi.  

## 📊 Veri Seti / Dataset
- 5 komut için ~1000 ses kaydı toplandı.  
- Kayıtlar `.wav` formatına dönüştürüldü.  
- Gürültü temizleme, sessizlik kesme ve normalizasyon uygulandı.  
- MFCC özellikleri çıkarılarak model eğitildi.  

**Komutlar / Commands:**  
- 🟥 **Dur** → Stop  
- 🟩 **Düz Devam Et** → Go Forward  
- 🟦 **Sağ Dön** → Turn Right  
- 🟨 **Sola Dön** → Turn Left  
- 🟪 **Geri Dön** → Go Back  

## ⚙️ Metodoloji / Methodology
1. **Ön İşleme (Preprocessing):** Noise reduction, normalization, MFCC extraction.  
2. **Modelleme (Modeling):** CNN ile sınıflandırma + Siamese Network ile speaker verification.  
3. **Donanım (Hardware):** Arduino tabanlı köpek robot, servo motorlar, seri port iletişimi.  

## 🛠️ Kullanılan Teknolojiler / Technologies
- **Python:** Librosa, TensorFlow/Keras, NumPy, Pandas  
- **Arduino C++:** Servo motor kontrolü  
- **GUI:** Tkinter  
- **Bağlantı:** Serial Communication (Python ↔ Arduino)  

Notlar / Notes
Dataset çok büyük olduğundan GitHub’a yüklenmemiştir.
Kullanıcı kendi ses datasetini kaydedebilir veya hazır datasetler kullanabilir.

Arduino
akilli_kopek.ino dosyasını Arduino IDE ile aç.
Arduino kartına yükle.
Python’dan gelen F, B, L, R, S komutlarını işler.

## 🚀 Nasıl Çalıştırılır? / How to Run
### Python
```bash
python train_model.py
python realTimeTest.py

👤Author
 Sanam Faizi




