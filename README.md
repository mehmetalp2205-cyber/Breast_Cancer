 Derin Öğrenme ile Meme Kanseri Histopatolojik Görüntü Sınıflandırması

Bu proje, histopatolojik (mikroskobik doku) görüntüleri kullanarak meme kanserini teşhis etmek ve alt türlerini sınıflandırmak amacıyla geliştirilmiş kapsamlı bir Derin Öğrenme (Deep Learning) ve 
Bilgisayarlı Görü (Computer Vision) çalışmasıdır. 

Proje kapsamında sadece model eğitmekle kalınmamış; gerçek dünya tıbbi verilerinde karşılaşılan veri dengesizlikleri, aşırı öğrenme (overfitting) problemleri ve yapay zekanın "Kara Kutu" (Black Box)
handikabı gibi mühendislik problemlerine akademik ve modern çözümler (Focal Loss, Transfer Learning, Grad-CAM) üretilmiştir.

---

 Veri Seti ve Veri Hazırlığı (Data Preprocessing)

Projede Breast Cancer Histopathological Database veri seti kullanılmıştır. Ancak veri setinde ciddi bir sınıfsal dengesizlik (Class Imbalance) mevcuttu.

1. Veri Haritalandırma ve Temizlik: Klasör ağacındaki görüntüler taranarak 8 farklı alt türe (Adenosis, Ductal Carcinoma, Fibroadenoma vb.) göre etiketlendi. Toplam 7909 görüntü Pandas DataFrame'e aktarıldı.
2. Dengesizlik Tespiti: Yapılan analizde Ductal Carcinoma sınıfının 3451 görüntü ile domine ettiği, Adenosis sınıfının ise yalnızca 444 görüntüde kaldığı tespit edildi.
3. Veri Çoğaltma (Data Augmentation) ve Bölme: Veriler, sınıfların orantısını bozmamak için stratify parametresiyle %80 Eğitim ve %20 Doğrulama (Validation) olarak bölündü.
    Azınlık sınıfların ezberlenmesini önlemek için ImageDataGenerator ile rotasyon, çevirme ve zoom gibi piksel tabanlı çoğaltma işlemleri uygulandı.
4. Veri Temizliği : Dataset'deki verilen sonucun en doğru oranla çıkması için boş olup olmadığına , hata durumuna ve tekrar edip etmediğine bakıldı.

---

Model Mimarisi: Transfer Öğrenme (MobileNetV2)

Sıfırdan bir model eğitip donanım yorgunluğu yaratmak yerine, Google'ın ImageNet üzerinde eğittiği MobileNetV2 mimarisi temel alınarak Transfer Öğrenme (Transfer Learning) uygulanmıştır.

İkili (Binary) Model:İyi huylu (Benign) ve Kötü huylu (Malignant) teşhisi için.
8 Sınıflı (Multi-class) Model: 8 farklı kanser alt türünü ayırt edebilen, 256 nöronlu ve Softmax aktivasyonlu gelişmiş karar katmanı.

---

Adım Adım Mühendislik ve Optimizasyon Süreci

Modelin sadece çoğunluk sınıfını ezberlemesini engellemek ve gerçek bir doktor gibi zor vakalara odaklanmasını sağlamak için şu stratejiler izlendi:

1. Erken Durdurma (Early Stopping)
Modelin eğitim (Epoch) süresince sınav hatası (val_loss) düşmeyi bıraktığı an ezbere (overfitting) başladığı kabul edildi ve eğitim otomatik olarak kesilerek en zeki olduğu ağırlıklara geri
dönüldü (restore_best_weights=True).

2. İnce Ayar (Fine-Tuning)
MobileNetV2'nin temel çizgileri tanıyan ilk 100 katmanı donduruldu (Freeze). Son 50 katmanı ise kanser hücrelerine özel adapte olabilmesi için çok düşük bir öğrenme hızıyla (1e-4 ve 1e-5) eğitime açıldı.

3. Adalet Terazisi: Sınıf Ağırlıkları (Class Weights) ve Focal Loss
Sayısı az olan nadir kanser türlerini modelin göz ardı etmemesi için:
* Önce Scikit-Learn ile Sınıf Ağırlıkları hesaplandı (Nadir olan Adenosis'e 2.23x ceza puanı, çok olan Ductal Carcinoma'ya 0.29x ceza puanı verildi).
* Daha sonra literatürdeki en modern çözümlerden biri olan Focal Loss (gamma=2.0) algoritmasına geçilerek, modelin sadece hata yaptığı zorlu hücrelere dinamik olarak odaklanması sağlandı.

---

Sonuçlar ve Tıbbi Değerlendirme

İkili Teşhis Başarısı (Benign vs Malignant):%95 Genel Doğruluk (Accuracy). Yanlış alarm (False Positive) vakaları 20'ye düşürüldü. Kötü huylu kanseri yakalama duyarlılığı (Recall) %95 seviyesinde korundu.
8 Sınıflı Teşhis Başarısı:Focal Loss optimizasyonu sonrası, birbirine mikroskobik düzeyde son derece benzeyen 8 karmaşık sınıf üzerinde %75 Accuracy ve 0.74 Weighted F1-Score elde edildi.
Tıbbi Hata Analizi (Confusion Matrix): Karmaşıklık matrisi incelendiğinde, modelin en çok hata yaptığı yerin Lobular Carcinoma ile Ductal Carcinoma vakalarını karıştırması olduğu görüldü.
Bu durumun modelin başarısızlığından değil , bu iki tip hücrenin mikroskop altında birbirlerine çok benzerliğinden olduğu düşüncesindeyim.

---

Açıklanabilir Yapay Zeka (XAI): Grad-CAM Termal Haritalaması

Derin öğrenme modellerinin tıpta kullanılmasının önündeki en büyük engel olan "Kara Kutu" (Black Box) problemini aşmak için projeye Grad-CAM (Gradient-weighted Class Activation Mapping) algoritması entegre edilmiştir.

Sistem, "%98 eminim" demekle yetinmemiş; hastanın hücresine ait bir Termal Isı Haritası (Heatmap) üreterek türevsel matematik hesabı yapmış ve "Tam olarak şu kırmızı/sarı bölgelerdeki hücre bozulmalarına bakarak bu kararı verdim"
diyerek tıbbi kararını bir doktor gibi kanıtlamıştır. Bu durum, modelin veri setinin arka planını ezberlemediğini, nedensellik ilişkisi kurduğunu tescillemiştir.



---
*Bu proje, histopatolojik görüntü analizi ve medikal yapay zeka alanında klinik standartlara uygun bir karar destek sistemi (Clinical Decision Support System) tasarlamak amacıyla geliştirilmiştir.*
*BU PROJE KAPSAMINDA YAPAY ZEKA PROGRAMLARINDAN (AI) CİDDİ ŞEKİLDE YARARLANILMIŞTIR*


Yapay Zeka (AI) Kullanım Beyanı

Bu projenin araştırma ve geliştirme süreçlerinde, modern yazılım mühendisliği pratiklerine (AI-Assisted Development) uygun olarak üretken yapay zeka araçlarından bir asistan (copilot) olarak ciddi ölçüde faydalanılmıştır.
Yapay zeka, projeyi baştan sona yazan bir araç olarak değil; süreci hızlandıran, optimize eden ve analitik bakış açısı katan bir destekleyici olarak şu alanlarda kullanılmıştır:

* Kod Optimizasyonu ve Düzeni (Refactoring): Yazılan karmaşık kod bloklarının PEP 8 standartlarına uygun olarak temizlenmesi, modüler hale getirilmesi ve bellek yönetiminin (variable overwrite önlemleri vb.) optimize edilmesi.
* Hata Ayıklama (Debugging): Model eğitimi ve matris çizimleri sırasında karşılaşılan boyut uyuşmazlığı (dimension mismatch) gibi spesifik hataların hızlıca tespit edilip çözülmesi.
* Literatür Taraması ve Terminoloji: Ductal Carcinoma , Fibroadenoma gibi tıbbi doku türlerinin yapısal benzerliklerinin araştırılması ve Focal Loss, Grad-CAM gibi ileri düzey derin öğrenme
   algoritmalarının matematiksel arka planlarının raporlanması.
