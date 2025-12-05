Bu proje, bir kargo kutusunun genişlik (x1​) ve yükseklik (x2​) boyutlarını, belirlenen mühendislik ve lojistik kısıtlamaları altında en yüksek faydayı (fitness) sağlayacak şekilde bulan bir Elitist Genetik Algoritma (GA) uygulamasıdır.

## Projenin Amacı

Amaç, aşağıdaki Amaç Fonksiyonu (y) ile tanımlanan fayda değerini maksimize eden x1​ ve x2​ değerlerini bulmaktır.
Maksimize Et: y=x1​⋅x2​−0.1x12​−0.1x22​

Burada x1​ (Genişlik) ve x2​ (Yükseklik) cm cinsinden boyutlardır. Amaç fonksiyonu, temel olarak hacim (x1​⋅x2​) üzerinde yoğunlaşırken, aşırı büyük boyutları penaltı terimleri (−0.1x12​ ve −0.1x22​) ile cezalandırarak daha dengeli ve optimize edilmiş çözümlereyönlendirmeyi sağlar.
## Optimizasyon Kısıtları

Algoritma, çözümleri değerlendirirken (fitness hesaplarken) aşağıdaki dört temel kısıta uyulmasını zorunlu kılar. Kısıtları ihlal eden çözümler, algoritmada eleme cezası (-999999 fitness değeri) ile elenir.

Kısıt,Açıklama
1. Raf Sığdırma,x1​⋅x2​≤600 (Maksimum yüzey alanı)
2. Minimum Genişlik,x1​≥15 (cm)
3. Genişlik Aralığı,10≤x1​≤40 (cm)
4. Yükseklik Aralığı,5≤x2​≤20 (cm)

   ## Genetik Algoritma Yapısı

Projede kullanılan genetik algoritma, Elitist Seçim mantığıyla çalışarak her jenerasyonda en iyi çözümlerin korunmasını sağlar.
1. Birey Temsili

    Birey (Kromozom): İki boyutlu bir liste/dizi [x1, x2].

    Genler: x1​ (genişlik) ve x2​ (yükseklik) değişkenleri.

2. Başlangıç Popülasyonu (populasyon_olustur)

    Popülasyon, başlangıçta kısıtlara uyan, ancak bilerek daha düşük x1​ ve x2​ değerlerinden (x1 ∈ [15, 22], x2 ∈ [5, 12]) rastgele seçilerek oluşturulur. Bu, algoritmanın düşük fitness değerinden başlayarak daha iyi çözümlere doğru evrilmesini gözlemlemeyi amaçlar.

3. Fitness Fonksiyonu (fitness_hesapla)

    Bireyin değerini hesaplar.

    Önce kisit_kontrolu ile kısıtların tamamını kontrol eder.

    Kısıtlara uyuyorsa amaç fonksiyonu değerini (amac_fonksiyonu) döndürür.

    Kısıtlara uymuyorsa çok kötü bir değer (-999999) döndürerek bireyin elendiğini belirtir.

4. Çaprazlama (caprazlama)

    İki ebeveynin genlerinin ağırlıklı ortalaması alınarak iki yeni çocuk üretilir (Uniform Crossover'a benzer).

        Çocuk 1: %70 Ebeveyn 1 + %30 Ebeveyn 2

        Çocuk 2: %30 Ebeveyn 1 + %70 Ebeveyn 2

5. Mutasyon (mutasyon)

    Her bir genin (%15 olasılıkla) küçük bir rastgele miktar değiştirilmesi (eklenip çıkarılması) esasına dayanır.

    Değişim miktarı, ilgili genin aralığının (örneğin x1​ için [10,40]) %5'i civarında seçilerek ne çok küçük ne de çok büyük mutasyonlar sağlanır.

    Mutasyon sonrası, genlerin sınır aralığı dışına çıkmadığı kontrol edilir.

6. Elitist Seçim

    Yeni nesil, mevcut ebeveynler ile üretilen çocukların birleştiği büyük bir Aday Havuzundan seçilir.

    Bu havuzdaki en yüksek fitness değerine sahip ilk N (popülasyon boyutu) birey seçilerek bir sonraki jenerasyonu oluşturur. Bu elitist yaklaşım, her jenerasyonda en iyi çözümün kaybolmamasını garanti eder.
