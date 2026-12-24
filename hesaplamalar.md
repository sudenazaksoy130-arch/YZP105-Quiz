Spam Tespit Sistemi - Olasılık Hesaplamaları
1. Sistemin Amacı

Bu yapay zekâ sisteminin amacı, üniversiteye gelen e-postaları inceleyerek istenmeyen spam e-postaları tespit etmektir. Böylece kullanıcıların gereksiz ve şüpheli e-postalardan korunması amaçlanır.

2. Sistemin Girdileri ve Çıktıları

Girdiler:

E-posta başlığı
E-posta içeriği
Gönderen bilgisi
E-postadaki bağlantılar

Çıktılar:

Spam olarak işaretleme
Normal e-posta olarak değerlendirme
3. Sistemin Hatalı Kararları
Yanlış Pozitif: Normal bir e-postanın yanlışlıkla spam olarak işaretlenmesidir.
Yanlış Negatif: Gerçek bir spam e-postanın normal olarak değerlendirilmesidir.
4. Olasılık Hesaplamaları

Verilen tabloya göre toplam 200 e-posta incelenmiştir.

Soru 1: Rastgele seçilen bir e-postanın spam olma olasılığı

Gerçek spam e-posta sayısı: 40

Toplam e-posta sayısı: 200

Formül:

P(Spam) = Gerçek spam sayısı / Toplam e-posta sayısı

P(Spam) = 40 / 200 = 0,20

Sonuç: %20

Soru 2: Gerçek bir spam e-postanın sistem tarafından spam olarak işaretlenme olasılığı

Doğru tespit edilen spam sayısı: 30

Gerçek spam sayısı: 40

Formül:

P(Spam olarak işaretlenme | Gerçek spam) = 30 / 40

P = 0,75

Sonuç: %75

Soru 3: Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

Yanlışlıkla spam olarak işaretlenen normal e-posta sayısı: 16

Toplam normal e-posta sayısı: 160

Formül:

P(Yanlış spam) = 16 / 160

P = 0,10

Sonuç: %10

Soru 4: Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

Spam olarak işaretlenen toplam e-posta sayısı: 46

Bunlardan gerçekten spam olan: 30

Formül:

P(Gerçek spam | Spam olarak işaretlendi) = 30 / 46

P ≈ 0,6522

Sonuç: %65,22

5. Genel Değerlendirme

Yapılan hesaplamalara göre sistem gerçek spam e-postaların %75'ini doğru tespit etmiştir. Ancak normal e-postaların %10'unu yanlışlıkla spam olarak işaretlemiştir.

Spam olarak işaretlenen e-postaların yalnızca %65,22'sinin gerçekten spam olduğu görülmektedir. Bu nedenle sistemin daha doğru karar verebilmesi için geliştirilmesi ve bazı e-postaların insan tarafından kontrol edilmesi önemlidir.
