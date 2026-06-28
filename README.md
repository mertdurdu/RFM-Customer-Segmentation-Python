#  Müşteri Segmentasyonu ve RFM Analizi (Customer Segmentation with RFM)

Bu proje, Python ve Pandas kullanılarak gerçek dünya e-ticaret verileri üzerinden müşteri davranışlarını analiz etmeyi ve aksiyona dönüştürülebilir CRM stratejileri üretmeyi amaçlamaktadır. Matematik mühendisliği prensipleriyle ham veriler standartlaştırılmış, çeyreklik (quantile) hesaplamalarıyla skorlanmış ve iş dünyası standartlarında segmentlere ayrılmıştır.

##  Projenin Amacı
Şirketlerin kısıtlı pazarlama bütçelerini optimize etmek, müşteri terk oranını (churn) düşürmek ve karlılığı artırmak amacıyla "doğru müşteriye doğru strateji" yaklaşımını algoritmik olarak modellemektir. 

##  Kullanılan Teknolojiler
* **Dil:** Python 3
* **Kütüphaneler:** Pandas, NumPy, Datetime
* **Metrikler:** Recency (Yenilik), Frequency (Sıklık), Monetary (Parasal Değer)
* **Kavramlar:** Keşifçi Veri Analizi (EDA), Veri Temizleme, RegEx ile Pattern Matching, RFM Skorlaması.

##  Temel İş İçgörüleri (Business Insights)
Proje sonucunda elde edilen gruplama tablosuna göre şu stratejik kararlar alınmıştır:

1. **Uykudakiler Sorunu (1065 Müşteri):** Şirketin en büyük müşteri grubunu oluşturmalarına rağmen ortalama 218 gündür inaktiftirler. Yüksek maliyetli reklamlar yerine maliyetsiz geri kazanım (win-back) e-postaları ile hedeflenmelidir.
2. **Şampiyonların Gücü (633 Müşteri):** Müşteri tabanının küçük bir kısmını oluşturmalarına rağmen kişi başı ortalama 6.857 birim harcama ile ana geliri sırtlamaktadırlar (Pareto İlkesi). Bu gruba standart indirimler değil, aidiyet artırıcı VIP hizmetler sunulmalıdır.
3. **Kaybedemeyeceklerimiz Alarmı (63 Müşteri):** Geçmişte ortalama 8 kez alışveriş yapıp yüksek gelir bırakan bu elit grup, 133 gündür işlem yapmamıştır. Müşteri temsilcileri tarafından acil olarak birebir temasa geçilmelidir.

##  Proje Adımları
1. **Veri Temizleme (Data Cleaning):** Eksik müşteri numaraları (NaN) ve iptal edilen faturaya ait aykırı değerler veri setinden arındırıldı.
2. **RFM Metriklerinin Hesaplanması:** Her bir müşteri bazında (groupby) R, F ve M değerleri hesaplandı.
3. **Skorlama (Scoring):** Sürekli sayısal değişkenler, `pd.qcut` fonksiyonu ile 1-5 arası kategorik skorlara dönüştürüldü.
4. **Segmentasyon:** RegEx kullanılarak sayısal skorlar, literatürdeki "Şampiyonlar", "Risk Altındakiler" gibi operasyonel segmentlere eşlendi.

---
*Analitik problem çözme yeteneğimi hazine analitiği ve CRM vizyonuyla birleştirerek, veriyi sadece kodlayan değil, şirketin finansal stratejisine yön veren projeler üretmeye odaklanıyorum.*
