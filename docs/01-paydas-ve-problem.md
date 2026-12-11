# 1. Paydaş Analizi ve Problem Tanımı

> **Yaklaşım:** Çözüm tasarlamadan önce süreçten kimin etkilendiğini, kimin karar verdiğini ve problemin ölçülebilir etkisini ortaya koyuyoruz. Böylece sonraki bölümlerdeki gereksinimler, belirli bir paydaşın belirli bir ihtiyacına dayanır.

## 1.1 Bağlam

Örnek Moda, web sitesi ve mobil uygulama üzerinden giyim satan orta ölçekli bir e-ticaret şirketidir. Ayda yaklaşık 20.000 sipariş alır ve bunların yaklaşık 3.000'i iade edilir (bkz. [varsayımlar](../varsayimlar.md)).

İade süreci bugün büyük ölçüde elle yürütülüyor:

1. Müşteri iade talebini e-postayla iletir.
2. Müşteri hizmetleri talebi okur, eksik bilgi varsa müşteriye geri yazar ve talebi Excel'e işler.
3. Depo ile e-posta veya telefonla yazışılır; ürün geldiğinde depo kontrol eder ve sonucu yine e-postayla bildirir.
4. Finans, Excel listesine bakarak iade ödemesini haftada iki kez toplu olarak yapar.
5. Müşteri süreç boyunca durumunu göremediği için sık sık "iadem nerede?" diye yazar.

Talepten para iadesine kadar geçen süre **7–10 gündür**.

## 1.2 Paydaş Analizi

| # | Paydaş | Rolü | Süreçteki beklentisi / acısı | Etki (güç) | İlgi |
|---|---|---|---|---|---|
| P1 | **Müşteri** | İade talebini başlatır, ürünü gönderir | Parasını hızlı almak, ne olduğunu bilmek. Bugün belirsizlik yaşıyor ve tekrar tekrar soru sormak zorunda kalıyor. | Orta (dolaylı: yorumlar, tekrar alışveriş) | Yüksek |
| P2 | **Müşteri hizmetleri ekibi** (10 kişi) | Talepleri okur, sınıflandırır, Excel'e işler, müşteriyle yazışır | Mesainin ~%55'i tekrarlayan iade işleriyle geçiyor; "iadem nerede?" e-postaları iş yükünü katlıyor. | Orta | Yüksek |
| P3 | **Depo iade kabul** (3 kişi) | Gelen ürünü kontrol eder, durumunu bildirir | Hangi paketin geleceğini önceden bilmiyor; sonucu e-postayla bildirmek zaman alıyor. | Orta | Yüksek |
| P4 | **Finans** (1 kişi) | İade ödemesini yapar | Excel'deki hatalı veya eksik satırlar yüzünden ödeme öncesi kontrol yapmak zorunda kalıyor. | Orta | Orta |
| P5 | **E-ticaret operasyon müdürü** | Proje sponsoru, bütçe ve öncelik kararı verir | Maliyeti düşürmek, müşteri memnuniyetini artırmak, yasal süreleri riske atmamak. | **Yüksek** | **Yüksek** |
| P6 | **Yazılım ekibi** | Çözümü geliştirir ve test eder | Net, test edilebilir gereksinimler. Mevcut sistemlerle (sipariş, ödeme, kargo) entegrasyon kapsamının belli olması. | Yüksek | Orta |
| P7 | **Kategori / satın alma** | Ürün çeşitliliğinden ve tedarikçilerden sorumlu | İade nedenlerini ürün bazında görmek (ör. "bu pantolonun kalıbı küçük"). Bugün bu veri Excel'de serbest metin olarak kalıyor. | Orta | Orta |
| P8 | **Hukuk / KVKK sorumlusu** | Mevzuata uygunluğu denetler | Cayma ve iade sürelerine uyulması; müşteri verisinin yapay zekâ servislerine güvenli aktarılması. | Yüksek | Düşük |
| P9 | **Kargo firması** (dış) | İade paketini taşır | Doğru iade kodu ve adres bilgisi. | Düşük | Düşük |

### Güç / İlgi Matrisi

|  | **Düşük ilgi** | **Yüksek ilgi** |
|---|---|---|
| **Yüksek güç** | **Memnun tut:** Hukuk/KVKK (P8), Yazılım ekibi (P6) | **Yakından yönet:** Operasyon müdürü (P5) |
| **Düşük / orta güç** | **İzle:** Kargo firması (P9) | **Sürekli bilgilendir:** Müşteri (P1), Müşteri hizmetleri (P2), Depo (P3), Finans (P4), Kategori (P7) |

**Bu matrisin işe yarayan sonuçları:**

- **P5 (sponsor)** her kapsam ve öncelik kararında onay verir.
- **P2 ve P3** sürecin gerçek uygulayıcılarıdır. AS-IS modeli onlarla yapılacak görüşmelerle doğrulanır; TO-BE modeli onlara gösterilmeden onaylanmaz.
- **P8 (KVKK)** projeye ilgisi düşük görünse de yapay zekâ kullanımı nedeniyle erkenden dahil edilmelidir. Geç dahil edilirse projeyi durdurabilir.

## 1.3 Problem Tanımı

| | |
|---|---|
| **Problem** | Müşteri iade süreci e-posta, Excel ve departmanlar arası yazışmalarla elle yürütülüyor; süreç boyunca durum bilgisi tek bir yerde tutulmuyor. |
| **Etkilenenler** | Müşteriler, müşteri hizmetleri, depo, finans |
| **Etkisi** | • Talepten para iadesine 7–10 gün geçiyor.<br>• Taleplerin ~%55'inde müşteri en az bir kez "iadem nerede?" diye yazıyor; iade başına ortalama 4,5 e-posta.<br>• Müşteri hizmetleri mesaisinin ~%55'i (≈ 880 saat/ay) tekrarlayan iade işlerine gidiyor.<br>• Elle veri girişindeki ~%4 hata, yanlış veya geciken ödemelere yol açıyor.<br>• İade nedenleri yapılandırılmamış olduğundan ürün kaynaklı sorunlar tespit edilemiyor.<br>• Yoğun dönemlerde 14 günlük yasal iade süresinin aşılma riski var. |
| **Başarılı bir çözüm** | İade talebini yapılandırılmış biçimde alır, rutin adımları otomatikleştirir, müşteriye durumu kendiliğinden bildirir ve ekibin yalnızca istisnai durumlarla ilgilenmesini sağlar. Böylece iade süresi ve elle yapılan iş belirgin biçimde azalır. |

### Taslak hedefler

Hedefler [Bölüm 8](08-kpi-ve-kazanim.md)'de KPI olarak ölçülebilir hale getirilecektir.

| # | Hedef | Bugün | Taslak hedef |
|---|---|---|---|
| H1 | İade süresini kısaltmak (depoya ulaşan paket → para iadesi) | ~4,5 gün ([Bölüm 2](02-as-is-surec.md#24-adım-süreleri): E+G+H) | ≤ 2 iş günü |
| H2 | "İadem nerede?" yazışmalarını azaltmak | Taleplerin %55'i | ≤ %15 |
| H3 | Elle yapılan işi azaltmak | Müşteri hizmetleri mesaisinin ~%55'i | ≤ %25 |
| H4 | İade nedenlerini raporlanabilir hale getirmek | Serbest metin, rapor yok | Taleplerin %100'ü kategorize |

## 1.4 Kapsam

| Kapsam içi | Kapsam dışı |
|---|---|
| Web ve mobil kanaldan gelen iade talepleri | Pazaryeri (ör. üçüncü taraf platform) iadeleri |
| İade talebinin alınması, sınıflandırılması, onaylanması | Değişim (iade yerine başka beden gönderme). Faz 2 adayı. |
| Depo kontrolü ve sonucun sisteme girilmesi | Kargo firmasının kendi operasyonu |
| Para iadesinin tetiklenmesi | Muhasebe kayıtları ve fatura iptali detayları |
| Müşteriye otomatik durum bildirimi | Ürün kalitesi iyileştirme aksiyonları (yalnızca veri sağlanır) |
| İade nedeni raporlaması | |

## 1.5 Açık Sorular

Gerçek bir projede bunlar ilk paydaş görüşmelerinde sorulurdu:

1. Müşteri hizmetleri e-posta dışında başka kanaldan (telefon, sosyal medya) da iade talebi alıyor mu?
2. Depo kontrolünde hangi kriterler uygulanıyor (etiket, kullanım izi, hijyen ürünleri)? Bu kriterler yazılı mı?
3. Finansın haftada iki toplu ödeme yapmasının nedeni teknik bir kısıt mı (banka/ödeme altyapısı), yoksa alışkanlık mı?
4. Şirketin halihazırda kullandığı bir müşteri hizmetleri yazılımı (ticket sistemi) var mı?
