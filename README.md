# Tork Görsel Üretim
Android 9+ ARM64, dikey sohbet ekranı, tamamen yerel metinden görsel üretimi. İlk model kurulumu internet ister. İnferans sırasında bulut, hesap, API anahtarı veya kredi kullanılmaz.
## İlk kurulum
1. Actions > Build Android APK veya Releases üzerinden test APK'sını yükle.
2. Ayarlar > Q4 modelini kur (Realistic Vision V6, yaklaşık 1.57 GB). İstersen Q8 (~1.77 GB) seç.
3. Türkçe komutları İngilizceye çevirmek için Ayarlar > Türkçe çeviri modelini kur. Çeviri cihaz içinde çalışır. İngilizce komut için bu şart değil.
4. Sohbette metni yaz. Nesne modu gerçek alfa kanallı PNG; yüzey modu tam renkli dokudur (kusursuz seamless garanti edilmez).
## Mimari
- stable-diffusion.cpp, gerçek SD1.5 çıkarımı, CPU ARM64, Q4/Q8 GGUF, mmap ve VAE tiling. Tek görsel, 384/512, 2–4 iş parçacığı, 12/18 adım.
- U2NetP, ONNX Runtime Android, 320x320 maske; model çıkarım süreci sonlandıktan sonra çalıştırılır.
- Isı ciddi seviyeye ulaşınca üretim iptal edilir; boş RAM düşükse başlatılmaz. Bu önlemler performans garantisi değildir.
- İlk sürümde GPU/NPU etkin değil. FP16 hazır model seçeneği yok; Q8 karma hassasiyetli quantizasyon, tüm tensörlerin INT8 olduğu anlamına gelmez. Fotoğraf gerçekçiliği ve hız cihazda test edilmeli.
- Google ML Kit yerel çeviri modeli ayrı indirilir. Üretimde internet bağlantısı gerekmez.
## Kaynaklar ve lisans
- https://github.com/leejet/stable-diffusion.cpp (MIT; upstream commit a0c8508e726d6620a6a7d34fa59c25a0fc43b5cf, lisans APK assets içinde)
- https://huggingface.co/second-state/Realistic_Vision_V6.0_B1-GGUF (SG161222 model, Second State quantizasyonu; türev modelin özgün lisans koşullarını da kontrol edin)
- https://github.com/xuebinqin/U-2-Net ve https://github.com/danielgatis/rembg (model dağıtımı)
- https://github.com/microsoft/onnxruntime
- https://developers.google.com/ml-kit/language/translation
## Durum
CI gerçek motoru kaynak kodundan derler. Fiziksel Snapdragon 6 Gen 3 üzerinde çıkarım henüz doğrulanmadı. Debug test APK'sı, Play Store sürümü değil.
