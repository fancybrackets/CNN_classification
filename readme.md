Görüntü Sınıflandırma Projesi: Mouse ve Uzaktan Kumanda Tanıma

Bu proje kapsamında, derin öğrenme yöntemleri kullanılarak iki farklı nesnenin (Mouse ve Uzaktan Kumanda) sınıflandırılması üzerine üç farklı model deneyi gerçekleştirilmiştir.
🚀 Uygulanan Modeller ve Yaklaşımlar
1. Model 1: Transfer Learning (VGG16)

Bu modelde, Google tarafından geliştirilen ve milyonlarca resimle eğitilmiş VGG16 mimarisi kullanılmıştır.

    Avantajı: Hazır ağırlıklar sayesinde çok düşük veri sayısıyla bile yüksek başarı oranına hızla ulaşılmıştır.

    Yöntem: Modelin temel katmanları dondurulmuş, son katmanlar projemize özel olarak yeniden eğitilmiştir.

2. Model 2: Basit CNN (Sıfırdan Eğitim)

Sıfırdan tasarlanan, üç adet evrişimli katman (Convolutional Layer) içeren temel bir yapay sinir ağıdır.

    Amacı: Küçük ölçekli bir ağın, herhangi bir hazır bilgi olmadan ham veriyi nasıl işlediğini gözlemlemek.

    Gözlem: Veri setinin benzer karelerden oluşması nedeniyle bu modelde ezberleme (Overfitting) riski tespit edilmiştir.

3. Model 3: Gelişmiş CNN (Hiperparametre Optimizasyonu)

Model 2'nin geliştirilmiş ve dayanıklı hale getirilmiş versiyonudur. Projenin final ve en başarılı modelidir.

    Uygulanan Teknikler: * Data Augmentation: Resimler döndürülerek ve kaydırılarak modelin ezberlemesi engellenmiştir.

        Dropout: Nöronların %50'si rastgele kapatılarak modelin gürbüzlüğü (Robustness) artırılmıştır.

        Learning Rate Tuning: Daha kararlı bir öğrenme için öğrenme hızı düşürülmüştür.

📊 Özet Sonuçlar

Proje sonunda yapılan kıyaslamada; Model 3'ün sadece pikselleri ezberlemekle kalmadığı, nesnelerin formlarını gürültülü ve zorlaştırılmış veri setinde dahi tanıyabildiği doğrulanmıştır.

Dosya Yapısı:

    model1.ipynb: Transfer Learning denemeleri.

    model2.ipynb: Temel CNN mimarisi.

    model3.ipynb: Veri artırımı ve Dropout eklenmiş final modeli.

    dataset/: Eğitim ve test görüntülerinin bulunduğu klasör.

Nasıl Çalıştırılır?

    Gerekli kütüphaneleri yükleyin: pip install tensorflow matplotlib pandas

    Notebook dosyalarını sırasıyla çalıştırarak modelleri eğitebilir ve sonuçları gözlemleyebilirsiniz.