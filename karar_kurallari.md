Spam Tespit Sistemi - Karar Kuralları
1. Giriş

Bu çalışmada yapay zekâ sisteminin e-postalara verdiği spam skorlarına göre üç farklı karar aralığı belirlenmiştir. Spam skoru, e-postanın spam olma ihtimalini yüzde olarak ifade etmektedir.

2. Belirlenen Karar Aralıkları

Sistemin karar kuralları aşağıdaki gibidir:

Spam Skoru	Verilecek Karar
%80 - %100	Doğrudan spam klasörüne gönder
%40 - %79	İnsan kontrolüne yönlendir
%0 - %39	Gelen kutusunda bırak
3. Karar Aralıklarının Belirlenme Nedeni

%80 ve üzerindeki skorlar yüksek spam ihtimali gösterdiği için bu e-postaların spam klasörüne gönderilmesi uygun görülmüştür.

%40 ile %79 arasındaki skorlar kesin bir karar vermek için yeterli görülmemiştir. Bu nedenle bu e-postaların insan tarafından kontrol edilmesi tercih edilmiştir.

%0 ile %39 arasındaki skorlar düşük spam ihtimali gösterdiği için e-postaların gelen kutusunda bırakılması kararlaştırılmıştır.

Bu eşikler örnek çalışma amacıyla belirlenmiştir. Gerçek bir sistemde eşikler test sonuçlarına göre yeniden düzenlenebilir.

4. Beş E-postaya Karar Kurallarının Uygulanması
E-posta	Spam Skoru	Verilen Karar
A	%95	Doğrudan spam klasörüne gönder
B	%72	İnsan kontrolüne yönlendir
C	%42	İnsan kontrolüne yönlendir
D	%15	Gelen kutusunda bırak
E	%83	Doğrudan spam klasörüne gönder
5. Sonuç ve Değerlendirme

Belirlenen karar kuralları beş e-posta üzerinde uygulanmıştır.

A ve E e-postaları yüksek spam skoruna sahip oldukları için spam klasörüne gönderilmiştir.

B ve C e-postaları orta seviyede spam skoruna sahip oldukları için insan kontrolüne yönlendirilmiştir.

D e-postası düşük spam skoruna sahip olduğu için gelen kutusunda bırakılmıştır.

Bu yöntem sayesinde yapay zekânın yanlış karar verme ihtimali azaltılabilir. Özellikle orta seviyedeki e-postaların insan tarafından kontrol edilmesi önemlidir.
