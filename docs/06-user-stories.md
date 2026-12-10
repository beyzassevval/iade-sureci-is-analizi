# 6. User Story'ler ve Kabul Kriterleri

> **Yaklaşım:** Her story bir role, bir ihtiyaca ve bir iş değerine dayanır ("… olarak, … istiyorum, böylece …"). Kabul kriterleri Given/When/Then biçimindedir; böylece her senaryo doğrudan bir test senaryosuna dönüşür ([Bölüm 7](07-test-senaryolari.md)). Her story'de en az bir olumsuz senaryo vardır. Story'ler [BRD](05-brd.md)'deki tüm Must gereksinimlerini karşılar.

## Story Haritası

| Kod | Rol | Story | Gereksinimler | Öncelik |
|---|---|---|---|---|
| [US-01](#us-01-formla-iade-talebi-oluşturma) | Müşteri | Formla iade talebi oluşturma | FR-01, FR-02, FR-05 | M |
| [US-02](#us-02-e-postayla-gelen-talebin-ayrıştırılması) | Müşteri | E-postayla gelen talebin ayrıştırılması | FR-03, FR-04 | S |
| [US-03](#us-03-iade-nedeninin-sınıflandırılması) | MH temsilcisi | İade nedeninin sınıflandırılması | FR-06, NFR-05, NFR-07 | M |
| [US-04](#us-04-rutin-talebin-otomatik-onaylanması) | Müşteri | Rutin talebin otomatik onaylanması | FR-07, FR-11, NFR-01 | M |
| [US-05](#us-05-istisna-kuyruğunun-yönetimi) | MH temsilcisi | İstisna kuyruğunun yönetimi | FR-08, FR-09 | M |
| [US-06](#us-06-depoda-iade-kontrolü) | Depo görevlisi | Depoda iade kontrolü | FR-12, FR-13, FR-14 | M |
| [US-07](#us-07-otomatik-para-iadesi) | Müşteri | Otomatik para iadesi | FR-15, NFR-02 | M |
| [US-08](#us-08-eşik-üstü-ödemelerin-onayı) | Finans uzmanı | Eşik üstü ödemelerin onayı | FR-16 | M |
| [US-09](#us-09-iade-durumunun-takibi) | Müşteri | İade durumunun takibi | FR-17, FR-18, NFR-03 | M |
| [US-10](#us-10-iade-nedeni-raporu) | Kategori uzmanı | İade nedeni raporu | FR-19 | S |

---

## US-01: Formla iade talebi oluşturma

**Bir müşteri olarak**, Siparişlerim sayfasından iade talebi oluşturmak **istiyorum**, **böylece** e-posta yazmadan ve eksik bilgi yüzünden beklemeden iade sürecini başlatabilirim.

```gherkin
Scenario: Teslim edilmiş sipariş için iade talebi oluşturma
  Given müşterinin 5 gün önce teslim edilmiş bir siparişi var
  When müşteri Siparişlerim'de bu siparişin "İade et" düğmesine basar
  And iade edilecek ürünü, adedi ve "Beden/kalıp uymadı" nedenini seçerek formu gönderir
  Then sipariş kaydına bağlı, benzersiz numaralı bir iade kaydı oluşturulur
  And müşteriye iade numarası ekranda gösterilir

Scenario: Zorunlu alan eksikken gönderim engellenir
  Given müşteri iade formunu açmıştır
  When müşteri iade nedenini seçmeden formu göndermeye çalışır
  Then form gönderilmez
  And "İade nedeni seçilmelidir" uyarısı ilgili alanın yanında gösterilir

Scenario: Teslim edilmemiş sipariş için iade seçeneği sunulmaz
  Given müşterinin durumu "Kargoda" olan bir siparişi var
  When müşteri Siparişlerim sayfasını görüntüler
  Then bu sipariş için "İade et" düğmesi gösterilmez
```

## US-02: E-postayla gelen talebin ayrıştırılması

**Bir müşteri olarak**, iade talebimi alıştığım gibi e-postayla da iletebilmek **istiyorum**, **böylece** formu bilmesem de talebim kaybolmaz.

```gherkin
Scenario: E-postadaki bilgiler tam ise iade kaydı oluşturulur
  Given müşteri sipariş numarasını, ürünü ve iade nedenini içeren bir e-posta göndermiştir
  When sistem e-postayı LLM ile ayrıştırır
  And sipariş numarası sipariş sistemindeki bir siparişle eşleşir
  Then form ile oluşturulanla aynı yapıda bir iade kaydı oluşturulur
  And kaydın kaynağı "e-posta" olarak işaretlenir

Scenario: E-postada bilgi eksikse müşteriye form bağlantısı gönderilir
  Given müşteri yalnızca "Pantolonu iade etmek istiyorum" yazan bir e-posta göndermiştir
  When sistem e-postayı ayrıştırır ve sipariş numarasını bulamaz
  Then iade kaydı oluşturulmaz
  And müşteriye iade formunun bağlantısını içeren otomatik bir yanıt gönderilir
  And bu işlem için müşteri hizmetlerine iş düşmez
```

## US-03: İade nedeninin sınıflandırılması

**Bir müşteri hizmetleri temsilcisi olarak**, müşterilerin serbest metin açıklamalarının otomatik sınıflandırılmasını **istiyorum**, **böylece** her talebi tek tek okumak zorunda kalmam ve yalnızca istisnalarla ilgilenirim.

```gherkin
Scenario: Açıklama sınıflandırılır ve istisna yoksa işaret konmaz
  Given yeni bir iade kaydında müşteri açıklaması "Bir beden küçük geldi" şeklindedir
  When sistem açıklamayı LLM'e gönderir
  Then kayda "Beden/kalıp" kategorisi, istisna işareti "yok" ve güven skoru yazılır

Scenario: Kusur bildiren açıklama istisna olarak işaretlenir
  Given müşteri açıklaması "Dikişi ilk yıkamada söküldü" şeklindedir
  When sistem açıklamayı sınıflandırır
  Then kayda "Kusurlu/hasarlı" kategorisi ve "kusur" türünde istisna işareti yazılır

Scenario: Kişisel veriler LLM'e gönderilmez
  Given müşteri açıklamasında telefon numarası ve adres bulunmaktadır
  When sistem açıklamayı LLM'e gönderir
  Then gönderilen metinde telefon numarası ve adres maskelenmiş olur
  And maskelenmiş metin denetim kaydına yazılır

Scenario: LLM servisine erişilemezse talep kaybolmaz
  Given LLM servisi yanıt vermemektedir
  When yeni bir iade kaydı sınıflandırılmaya çalışılır
  Then kayıt "Manuel inceleme" gerekçesiyle istisna kuyruğuna düşer
  And kayıt silinmez veya reddedilmez
```

## US-04: Rutin talebin otomatik onaylanması

**Bir müşteri olarak**, kurallara uygun iade talebimin hemen onaylanmasını **istiyorum**, **böylece** günlerce beklemeden ürünü kargoya verebilirim.

```gherkin
Scenario: Tüm kuralları sağlayan talep otomatik onaylanır
  Given teslimden itibaren 5 gün geçmiştir
  And ürün iadeye uygun bir kategoridedir
  And LLM istisna işareti koymamıştır ve güven skoru 0,92'dir
  When sistem otomatik onay kurallarını (R1–R5) çalıştırır
  Then talep 60 saniye içinde "Onaylandı" durumuna geçer
  And talebe bağlı bir iade barkodu üretilir ve müşteriye iletilir

Scenario: 14 günü aşmış talep istisna kuyruğuna düşer, reddedilmez
  Given teslimden itibaren 15 gün geçmiştir
  When sistem otomatik onay kurallarını çalıştırır
  Then talep "R1: süre aşımı" gerekçesiyle istisna kuyruğuna düşer
  And talep otomatik olarak reddedilmez

Scenario: Düşük güven skorlu talep insana yönlendirilir
  Given diğer tüm kurallar sağlanmıştır
  And LLM güven skoru 0,65'tir
  When sistem otomatik onay kurallarını çalıştırır
  Then talep "R5: düşük güven" gerekçesiyle istisna kuyruğuna düşer
```

## US-05: İstisna kuyruğunun yönetimi

**Bir müşteri hizmetleri temsilcisi olarak**, otomatik onaylanamayan talepleri gerekçeleriyle tek bir kuyrukta görmek ve karara bağlamak **istiyorum**, **böylece** e-posta kutusunda arama yapmadan istisnaları hızla çözerim.

```gherkin
Scenario: Temsilci istisnai talebi onaylar
  Given istisna kuyruğunda "R4: kusur" gerekçeli bir talep vardır
  When temsilci talebi inceleyip "Onayla" düğmesine basar
  Then talep "Onaylandı" durumuna geçer ve iade barkodu üretilir
  And onaylayan temsilci, zaman ve karar denetim kaydına yazılır

Scenario: Gerekçe girilmeden red verilemez
  Given temsilci istisna kuyruğundaki bir talebi incelemektedir
  When temsilci gerekçe alanını boş bırakarak "Reddet" düğmesine basar
  Then talep reddedilmez
  And "Red gerekçesi zorunludur" uyarısı gösterilir

Scenario: Temsilci LLM'in atadığı kategoriyi düzeltir
  Given LLM bir talebi "Beklentiyi karşılamadı" olarak sınıflandırmıştır
  When temsilci kategoriyi "Kusurlu/hasarlı" olarak değiştirir
  Then kayıttaki kategori güncellenir
  And düzeltme, LLM doğruluk ölçümü için ayrıca kaydedilir
```

## US-06: Depoda iade kontrolü

**Bir depo görevlisi olarak**, gelen paketin barkodunu okuttuğumda ilgili iade kaydının açılmasını **istiyorum**, **böylece** paketi talep ile eşleştirmek için Excel'de arama yapmam veya müşteri hizmetlerine sormam gerekmez.

```gherkin
Scenario: Beklenen iadeler listelenir
  Given onaylanmış ve kargoya verilmiş 40 iade vardır
  When depo görevlisi "Beklenen iadeler" ekranını açar
  Then 40 iadenin tamamı iade numarası ve ürün bilgisiyle listelenir

Scenario: Barkod okutulunca kayıt açılır ve ürün uygun bulunur
  Given depoya barkodlu bir iade paketi ulaşmıştır
  When depo görevlisi barkodu okutur
  Then ilgili iade kaydı ve kontrol kriterleri listesi açılır
  When görevlisi tüm kriterleri işaretleyip "Uygun" sonucunu girer
  Then kayıt "Depo onayladı" durumuna geçer

Scenario: Uygun olmayan üründe gerekçe ve fotoğraf zorunludur
  Given depo görevlisi bir iade kaydını açmıştır
  When görevlisi fotoğraf eklemeden "Uygun değil" sonucunu kaydetmeye çalışır
  Then sonuç kaydedilmez
  And "Gerekçe ve fotoğraf zorunludur" uyarısı gösterilir

Scenario: Uygun olmayan ürün müşteri hizmetlerine aktarılır
  Given depo görevlisi gerekçe ve fotoğrafla "Uygun değil" sonucunu kaydetmiştir
  Then talep "Depo reddi" gerekçesiyle istisna kuyruğuna düşer
  And ödeme tetiklenmez
```

## US-07: Otomatik para iadesi

**Bir müşteri olarak**, ürünüm depoda uygun bulunduğu anda paramın iade edilmesini **istiyorum**, **böylece** haftanın belirli günlerini beklemek zorunda kalmam.

```gherkin
Scenario: Eşik altındaki ödeme otomatik tetiklenir
  Given iade tutarı 650 TL'dir
  And müşterinin son 30 günde başka iadesi yoktur
  When depo kaydı "Uygun" olarak işaretler
  Then para iadesi 15 dakika içinde ödeme altyapısına iletilir
  And kayıt "Ödeme yapıldı" durumuna geçer

Scenario: Depo onayı olmadan ödeme yapılmaz
  Given talep onaylanmış ancak paket henüz depoya ulaşmamıştır
  When ödeme işlemleri çalışır
  Then bu talep için ödeme tetiklenmez
```

## US-08: Eşik üstü ödemelerin onayı

**Bir finans uzmanı olarak**, yalnızca yüksek tutarlı veya şüpheli iade ödemelerini kontrol etmek **istiyorum**, **böylece** tüm ödemeleri elle karşılaştırmadan riskli işlemleri denetleyebilirim.

```gherkin
Scenario: 5.000 TL ve üzeri ödeme finans onayına düşer
  Given iade tutarı 6.200 TL'dir
  When depo kaydı "Uygun" olarak işaretler
  Then ödeme otomatik tetiklenmez
  And talep finans onay kuyruğuna düşer

Scenario: Aynı müşterinin 30 gündeki 3. iadesi finans onayına düşer
  Given müşterinin son 30 günde 2 tamamlanmış iadesi vardır
  And yeni iadenin tutarı 400 TL'dir
  When depo kaydı "Uygun" olarak işaretler
  Then talep "Sık iade" gerekçesiyle finans onay kuyruğuna düşer

Scenario: Finans onayından sonra ödeme tetiklenir
  Given finans onay kuyruğunda bir talep vardır
  When finans uzmanı talebi onaylar
  Then para iadesi ödeme altyapısına iletilir
  And onaylayan kişi ve zaman denetim kaydına yazılır
```

## US-09: İade durumunun takibi

**Bir müşteri olarak**, iademin hangi aşamada olduğunu sormadan bilmek **istiyorum**, **böylece** müşteri hizmetlerine "iadem nerede?" diye yazmak zorunda kalmam.

```gherkin
Scenario: Durum değişikliğinde bildirim gönderilir
  Given bir iade kaydı "Onaylandı" durumundadır
  When kayıt "Depoya ulaştı" durumuna geçer
  Then müşteriye 5 dakika içinde e-posta ve SMS bildirimi gönderilir

Scenario: Müşteri iade geçmişini görür
  Given bir iade kaydı "Alındı", "Onaylandı" ve "Depoya ulaştı" adımlarından geçmiştir
  When müşteri Siparişlerim'de iade detayını açar
  Then üç adım tarih ve saatleriyle birlikte sırayla gösterilir

Scenario: Red bildiriminde gerekçe yer alır
  Given müşteri hizmetleri bir talebi "Ürün kullanılmış" gerekçesiyle reddetmiştir
  When müşteriye red bildirimi gönderilir
  Then bildirimde red gerekçesi ve ürünün müşteriye geri gönderileceği bilgisi yer alır
```

## US-10: İade nedeni raporu

**Bir kategori uzmanı olarak**, iade nedenlerini ürün bazında görmek **istiyorum**, **böylece** kalıbı hatalı veya görseli yanıltıcı ürünleri tespit edip tedarikçiyle ya da içerik ekibiyle çalışabilirim.

```gherkin
Scenario: Ürün bazında neden dağılımı görüntülenir
  Given seçilen ayda bir ürün için 120 iade kaydı vardır
  When kategori uzmanı iade nedeni raporunu bu ürün ve ay için açar
  Then 120 kaydın altı neden kategorisine dağılımı adet ve yüzde olarak gösterilir

Scenario: Rapor kişisel veri içermez
  Given kategori uzmanı iade nedeni raporunu açmıştır
  Then raporda müşteri adı, iletişim bilgisi veya müşteri açıklamasının tam metni yer almaz
```

---

## Tamamlanma Tanımı (Definition of Done)

Bir story ancak şu koşulların hepsi sağlandığında "tamamlandı" sayılır:

- Tüm kabul kriteri senaryoları test ortamında geçti.
- İlgili test senaryoları ([Bölüm 7](07-test-senaryolari.md)) çalıştırıldı ve sonuçları kaydedildi.
- Rol bazlı yetkilendirme (NFR-09) ve denetim kaydı (NFR-10) gereksinimleri ilgili ekranlarda doğrulandı.
- Ürün sahibi ve ilgili paydaş (ör. depo story'si için depo sorumlusu) kabul etti.

> **Not:** Story puanlaması (efor tahmini) yazılım ekibi tarafından sprint planlamasında yapılır; iş analisti bu tahmini yapmaz.
