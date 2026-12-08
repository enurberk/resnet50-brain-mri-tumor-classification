# ResNet50 ile Beyin MR Görüntülerinde Tümör Sınıflandırması

Bu depo, *Transfer Öğrenme ile Beyin MR Görüntülerinden Tümör Tespiti* kitap bölümünün deney kodunu içerir. ImageNet üzerinde önceden eğitilmiş ResNet50, MR görüntülerini tümör var (`yes=1`) ve tümör yok (`no=0`) olarak sınıflandırır.

## Google Colab’da çalıştırma

1. [Notebook’u Colab’da açın](https://colab.research.google.com/github/enurberk/resnet50-brain-mri-tumor-classification/blob/main/ResNet50_Beyin_MR_Transfer_Ogrenme.ipynb).
2. Varsa **Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU** seçin.
3. Hücreleri sırayla çalıştırın. Veri kümesi Kaggle’dan indirilir ve ImageNet ağırlıkları ilk çalıştırmada yüklenir. Notebook beş çapraz doğrulama katı ve ayrı bir nihai model eğitimi yürütür.
4. Çıktıları Colab çalışma dizininden indirin. Yerel kullanımda uyumlu bir Python ve TensorFlow ortamında `pip install -r requirements.txt` çalıştırıp notebook’u Jupyter ile açın.

## Veri kümesi ve değerlendirme

[Chakrabarty (2019) – Brain MRI Images for Brain Tumor Detection](https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection)

Referans arşivdeki 253 görüntü dosyası iki farklı konumda yer aldığı için 506 dosya taranmıştır. SHA-256 ile birebir aynı içeriğe sahip 278 dosya çıkarılmış, 141 tümörlü ve 87 tümörsüz olmak üzere 228 görüntü kalmıştır. Etiketler Kaggle klasörlerinden alınmıştır. Veriler tabakalı olarak 159 eğitim, 34 doğrulama ve 35 sabit test görüntüsüne ayrılmıştır. Beş katlı tabakalı çapraz doğrulama test dışında kalan 193 görüntüyle yürütülmüştür.

Girdiler yaklaşık baş konturuna göre maskelenip kırpılır ve 224 × 224 RGB biçimine getirilir. Özellik çıkarma aşamasında en fazla 8 tur (öğrenme oranı `1e-4`), ince ayarda en fazla 15 tur (`1e-5`) kullanılır. Erken durdurma bekleme süresi üç tur, karar eşiği 0,50 ve rastgelelik tohumu 42’dir.

## Kitap bölümündeki referans sonuçlar

| Ölçüt | Sabit test (35 görüntü) | Beş katlı çapraz doğrulama ortalaması ± örnek standart sapma |
| --- | ---: | ---: |
| Doğruluk | %74,29 | %88,15 ± 7,10 yüzde puanı |
| Kesinlik | %78,26 | %88,26 ± 8,72 yüzde puanı |
| Duyarlılık | %81,82 | %94,13 ± 2,25 yüzde puanı |
| Özgüllük | %61,54 | %78,57 ± 17,79 yüzde puanı |
| F1 skoru | %80,00 | %90,92 ± 5,04 yüzde puanı |
| ROC-AUC | 0,780 | 0,912 ± 0,084 |

Sabit test karışıklık matrisi `[[8, 5], [4, 18]]` olarak elde edilmiştir. Satırlar gerçek, sütunlar tahmin edilen sınıfı gösterir ve sınıf sırası `[0, 1]`’dir. Doğruluk, kesinlik, duyarlılık ve özgüllük için %95 Wilson güven aralıkları hesaplanır. Yeniden çalıştırma sonuçları veri arşivi, paket sürümleri ve donanıma göre değişebilir.

## Çıktılar ve yorum

Notebook, çalışma dizinine `tablo_5_test_wilson.csv`, `capraz_dogrulama_ozeti.csv`, `capraz_dogrulama_katlar.csv`, `egitim_grafikleri.png`, `karisiklik_matrisi.png`, `deney_ozeti.json` ve `resnet50_beyin_mr.keras` dosyalarını yazar. `gradcam_ornekleri_temiz.png`, notebook’taki görsel denetim adımından sonra kaydedilir.

Grad-CAM için `conv5_block3_out` çıkışı kullanılır. Gerçek etiket ve tahmin karşılaştırılarak dört sonuç kategorisinin her birinden test kümesi sırasındaki ilk eşleşme seçilir. Isı haritaları tahmin edilen sınıf için oluşturulan nitel görselleştirmelerdir.

Veri ayrımı görüntü düzeyindedir. Hasta düzeyinde bağımsızlık ve klinik genellenebilirlik doğrulanamamıştır. Depo, araştırma ve eğitim amacıyla deney kodunu paylaşır. Veri kümesi, model ağırlıkları ve üretilen MR görselleri çalıştırma çıktılarıdır.

## Kaynaklar

- He, K., Zhang, X., Ren, S., & Sun, J. (2016). *Deep residual learning for image recognition*. CVPR. https://doi.org/10.1109/CVPR.2016.90
- Selvaraju, R. R., et al. (2017). *Grad-CAM: Visual explanations from deep networks via gradient-based localization*. ICCV. https://doi.org/10.1109/ICCV.2017.74
- Veri kümesi: https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

## Lisans ve kullanım

Bu depodaki örnek uygulama kodu eğitim ve akademik çalışma amaçlı paylaşılmıştır. **Veri kümesinin kullanım şartları Kaggle kaynak sayfasından ayrıca kontrol edilmelidir.** Lisans tercihi belirlenmediğinden depoya otomatik açık kaynak lisansı eklenmemiştir.
