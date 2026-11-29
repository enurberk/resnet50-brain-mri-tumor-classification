# ResNet50 ile Beyin MR Görüntülerinde Tümör Sınıflandırması

**TensorFlow / Keras · Google Colab · Transfer öğrenme · Grad-CAM**

Bu depo, *Transfer Learning ile Beyin MR Görüntülerinden Tümör Tespiti* başlıklı akademik kitap bölümü için geliştirilen örnek araştırma uygulamasını içerir. ResNet50, beyin MR görüntülerini **tümör var (`yes=1`)** / **tümör yok (`no=0`)** biçiminde sınıflandırır; sınıflandırma sonuçlarına ek olarak Grad-CAM haritaları oluşturur.

> **Uyarı:** Bu çalışma yalnızca araştırma ve eğitim amaçlıdır. Klinik tanı, tıbbi yönlendirme veya otomatik karar verme için doğrulanmış değildir.

## Hızlı başlangıç (Google Colab)

1. [`ResNet50_Beyin_MR_Transfer_Ogrenme.ipynb`](ResNet50_Beyin_MR_Transfer_Ogrenme.ipynb) dosyasını [Google Colab](https://colab.research.google.com/) ile açın (GitHub üzerinden de *Open in Colab* seçilebilir).
2. İsterseniz **Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU** seçin.
3. Hücreleri sırayla çalıştırın. Veri kümesi `kagglehub` üzerinden indirilecektir. İlk seferde ImageNet ağırlıkları da indirilir.
4. Sonuçları `outputs/` klasöründe inceleyin. Son hücre istenirse bu klasörü ZIP olarak paketler.

Yerel ortamda çalıştırmak için Python 3.10+ ve uyumlu TensorFlow kurulumu kullanın; `pip install -r requirements.txt` ardından Jupyter ile notebook'u açabilirsiniz. Bağımlılık sürümleri Colab ortamına göre farklılaşabilir.

## Notebook içeriği

| Aşama | İçerik |
|---|---|
| 1–2 | Ortam, Kaggle veri kümesi, SHA-256 tekrar kontrolü |
| 3–4 | Tabakalı eğitim/doğrulama/test ayrımı, 224×224 RGB görüntü hazırlama |
| 5–7 | ImageNet-ResNet50, özellik çıkarma ve ince ayar |
| 8–9 | Eğitim grafikleri, nihai test ölçütleri ve karışıklık matrisi |
| 10 | Grad-CAM ve MR görüntülerinin üzerine ısı haritası bindirme |
| 11 | Dosyaları kaydetme ve isteğe bağlı ZIP oluşturma |

## Veri kümesi

Chakrabarty, N. (2019). *Brain MRI Images for Brain Tumor Detection*. Kaggle: https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

Kaynak veri kümesinde `155 yes` ve `98 no` olmak üzere **253 görüntü** bulunur. İki klasör kopyasının iki kez taranmasını önlemek için notebook tek `yes/no` klasör çiftini kullanır. **Birebir aynı içeriğe sahip dosyalar** SHA-256 ile veri ayrımından önce kaldırılır. Daha önce yürütülen deneyde **228 benzersiz görüntü** (141 tümör var / 87 tümör yok), **159 eğitim / 34 doğrulama / 35 test** olarak kullanılmıştır. Bu sayılar veri sürümüne bağlıdır ve yeniden çalıştırıldığında doğrulanmalıdır.

Veri kümesinin hastalara ait benzersiz kimlikleri olmadığından, **hasta düzeyinde bağımsızlık garanti edilemez**. Tekrar temizliği, farklı biçimde kaydedilmiş aynı görüntüleri yakalamayabilir.

## İlk deneyde kullanılan hiperparametreler

| Ayar | Değer |
|---|---|
| Giriş | RGB 224 × 224 |
| Başlangıç ağırlıkları | ImageNet |
| Görüntü artırma | Rotation 0.03, Translation 0.05, Zoom 0.05 (yalnızca eğitim) |
| Bölme | Yaklaşık %70 eğitim, %15 doğrulama, %15 test (tabakalı, seed=42) |
| Batch / Dropout | 16 / 0.35 |
| Optimizasyon / Kayıp | Adam / Binary Crossentropy |
| Özellik çıkarma | En fazla 8 epoch; lr=1e-4 |
| İnce ayar | En fazla 5 epoch; lr=1e-5; son 20 katmanda BN hariç |
| Erken durdurma | `val_loss`, patience=3 |
| Karar eşiği | 0.50 (testte ayarlanmaz) |

## İlk deneyde bildirilen sonuçlar

Önceki çalışma kaydında 35 görüntülük test kümesi için karışıklık matrisi `[[7, 6], [0, 22]]` elde edilmiştir (satırlar gerçek, sütunlar tahmin; sınıf sırası `no=0`, `yes=1`). Buna göre doğruluk **%82,86**, kesinlik **%78,57**, duyarlılık **%100**, özgüllük **%53,85** ve F1-skoru **%88,00** olarak raporlanmıştır. Keras AUC yaklaşık **0,878** olarak ölçülmüştür.

**Bunlar notebook'un bu temiz sürümüyle yeniden ölçülmüş sonuçlar değildir.** Kod/data sürümü ve çalışma koşulları değişirse çıktılar farklı olabilir. Yeni sürüm nihai ROC-AUC'yi ayrıca `sklearn.metrics.roc_auc_score` ile hesaplar ve Keras AUC değerini de saklar. Test sonuçları hiperparametre belirlemek için kullanılmamalıdır.

## Çıktılar

Notebook `outputs/` altında şunları oluşturur: veri kontrol özeti (`veri_denetimi.json`), hash tabanlı ayrım manifesti (`veri_ayrimi.csv`), eğitim grafikleri (`egitim_grafikleri.png`), karışıklık matrisi (`karisiklik_matrisi.png`), Grad-CAM paneli (`gradcam_ornekleri.png`), deney özeti (`deney_ozeti.json`) ve model/ağırlık dosyaları.

Model ağırlıkları, veri kümesi, `.keras` dosyaları ve deney çıktıları **GitHub'a dahil edilmemiştir**. Kod, bunları çalıştırıldığında üretir. Veriyi veya hasta bilgisi içerebilecek tıbbi görüntüleri izinsiz yayımlamayın.

## Grad-CAM hakkında

Örnek panelde doğru pozitif, doğru negatif ve yanlış pozitif durumları gösterilir. Her harita **tahmin edilen sınıfı** açıklar: `yes` için modelin sigmoid çıkışı `p`, `no` için `1-p`. Grad-CAM bir **tümör segmentasyon maskesi değildir**; kırmızı alanlar anatomik olarak tümör kanıtı sayılmaz.

## Kaynaklar

- He, K., Zhang, X., Ren, S., & Sun, J. (2016). *Deep residual learning for image recognition*. CVPR. https://doi.org/10.1109/CVPR.2016.90
- Selvaraju, R. R., et al. (2017). *Grad-CAM: Visual explanations from deep networks via gradient-based localization*. ICCV. https://doi.org/10.1109/ICCV.2017.74
- Veri kümesi: https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

## Lisans ve kullanım

Bu depodaki örnek uygulama kodu eğitim ve akademik çalışma amaçlı paylaşılmıştır. **Veri kümesinin kullanım şartları Kaggle kaynak sayfasından ayrıca kontrol edilmelidir.** Lisans tercihi belirlenmediğinden depoya otomatik açık kaynak lisansı eklenmemiştir.
