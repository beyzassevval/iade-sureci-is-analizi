# 7. Test Senaryoları

> **Yaklaşım:** [Bölüm 6](06-user-stories.md)'daki her Given/When/Then senaryosu bir test senaryosuna (TC) dönüştürülmüştür. Bunlara ek olarak iş kurallarının eşik değerlerinde sınır değer testleri, fonksiyonel olmayan gereksinimler için ayrı testler ve süreci baştan sona izleyen uçtan uca senaryolar tasarlanmıştır. Her test bir gereksinime bağlıdır; bağlantılar [izlenebilirlik matrisinde](izlenebilirlik.md) toplanır. Test tasarımı sırasında gereksinimlerde netleşmemiş noktalar ortaya çıkmış, bunlar [7.6](#76-test-tasarımında-ortaya-çıkan-açık-sorular)'da listelenmiştir.

## 7.1 Test Stratejisi

| Test seviyesi | Ne doğrulanır? | Kim yapar? | Bu bölümde |
|---|---|---|---|
| Sistem testi | Fonksiyonel gereksinimler, iş kuralları ve sınır değerleri | Test ekibi | [7.2](#72-fonksiyonel-test-senaryoları), [7.3](#73-kural-ve-sınır-değer-testleri) |
| Entegrasyon testi | Sipariş sistemi, ödeme altyapısı, kargo, e-posta/SMS ve LLM servisiyle veri alışverişi | Yazılım ve test ekibi | Uçtan uca senaryolar içinde ([7.5](#75-uçtan-uca-senaryolar)) |
| Fonksiyonel olmayan testler | Performans, kapasite, dayanıklılık, KVKK, yetkilendirme, LLM kalitesi | Test ekibi, KVKK sorumlusu | [7.4](#74-fonksiyonel-olmayan-gereksinim-testleri) |
| Kullanıcı kabul testi (UAT) | Sürecin gerçek kullanıcıların işini görmesi | MH, depo ve finans temsilcileri | Kapsam dışı; uçtan uca senaryolar UAT'a temel olur |

**Test ortamı ve verisi:**

- Testlerde **gerçek müşteri verisi kullanılmaz**; sentetik müşteri, sipariş ve ürün kayıtları hazırlanır. Tek istisna, anonimleştirilmiş geçmiş açıklamalardan oluşan LLM değerlendirme setidir ([7.4.1](#741-llm-değerlendirme-seti)).
- Ödeme altyapısının test (sandbox) ortamı kullanılır; gerçek para hareketi olmaz.
- Süreye bağlı kurallar (14 gün, 30 gün) için test ortamında sistem tarihi ileri alınabilmelidir; aksi halde bu testler günlerce beklemeyi gerektirir.

**Önceliklendirme:** Bir testin önceliği, doğruladığı gereksinimin önceliğidir. Must gereksinimlerini doğrulayan testler, her sürümde yeniden koşulan regresyon setini oluşturur.

**Durum değerleri:** Çalıştırılmadı · Geçti · Kaldı · Engellendi (ön koşul sağlanamadığı için koşulamadı). Bu çalışmada sistem henüz geliştirilmediği için tüm testler "Çalıştırılmadı" durumundadır.

**Özet:**

| Grup | Test sayısı |
|---|---|
| Fonksiyonel (story kabul kriterleri ve ek olumsuz durumlar) | 35 (TC-01 – TC-35) |
| Kural ve sınır değer | 10 (TC-36 – TC-45) |
| Fonksiyonel olmayan | 9 (TC-46 – TC-54) |
| Uçtan uca | 3 (E2E-01 – E2E-03) |

## 7.2 Fonksiyonel Test Senaryoları

"Tür" sütunu: **O** = olumlu (beklenen akış), **N** = olumsuz (hata, engelleme veya istisna). Kabul kriterlerinde olmayan, test tasarımı sırasında eklenen senaryolar ✚ ile işaretlidir.

### US-01: Formla iade talebi oluşturma

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-01 | Teslim edilmiş sipariş için iade talebi | 5 gün önce teslim edilmiş S-1001 siparişi; 1 adet pantolon, neden "Beden/kalıp" | S-1001'e bağlı, benzersiz numaralı iade kaydı oluşur; iade numarası ekranda gösterilir | O | FR-01, FR-05 | Çalıştırılmadı |
| TC-02 | Zorunlu alan eksik | İade nedeni seçilmemiş form | Form gönderilmez; "İade nedeni seçilmelidir" uyarısı alanın yanında görünür; kayıt oluşmaz | N | FR-02 | Çalıştırılmadı |
| TC-03 | Teslim edilmemiş sipariş | Durumu "Kargoda" olan sipariş | Siparişlerim'de bu sipariş için "İade et" düğmesi görünmez | N | FR-01 | Çalıştırılmadı |
| TC-04 ✚ | Mükerrer gönderim | Müşteri "Gönder" düğmesine art arda iki kez basar | Yalnızca bir iade kaydı oluşur | N | FR-05 | Çalıştırılmadı |

### US-02: E-postayla gelen talebin ayrıştırılması

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-05 | Bilgileri tam e-posta | Sipariş no S-1002, ürün ve neden içeren e-posta | Form ile aynı yapıda iade kaydı oluşur; kaynak "e-posta" olarak işaretlenir | O | FR-03, FR-05 | Çalıştırılmadı |
| TC-06 | Sipariş numarası yok | "Pantolonu iade etmek istiyorum" yazan e-posta | Kayıt oluşmaz; müşteriye form bağlantılı otomatik yanıt gider; MH kuyruğuna iş düşmez | N | FR-04 | Çalıştırılmadı |
| TC-07 ✚ | Sipariş numarası eşleşmiyor | Sistemde olmayan S-9999 numarasını içeren e-posta | Kayıt oluşmaz; müşteriye form bağlantılı otomatik yanıt gider (bkz. açık soru S4) | N | FR-04 | Çalıştırılmadı |

### US-03: İade nedeninin sınıflandırılması

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-08 | Rutin açıklama | "Bir beden küçük geldi" | Kategori "Beden/kalıp", istisna işareti "yok", güven skoru kayıtta | O | FR-06 | Çalıştırılmadı |
| TC-09 | Kusur bildiren açıklama | "Dikişi ilk yıkamada söküldü" | Kategori "Kusurlu/hasarlı", istisna türü "kusur" | O | FR-06 | Çalıştırılmadı |
| TC-10 | Kişisel veri maskeleme | Telefon numarası ve adres içeren açıklama | LLM'e giden metinde telefon ve adres maskelidir; maskeli metin denetim kaydında | N | NFR-07 | Çalıştırılmadı |
| TC-11 | LLM servisine erişilemiyor | LLM servisi test ortamında kapatılır | Kayıt "Manuel inceleme" gerekçesiyle istisna kuyruğuna düşer; silinmez, reddedilmez | N | NFR-05 | Çalıştırılmadı |
| TC-12 ✚ | LLM geçersiz çıktı döndürüyor | LLM sahte servisi tanımsız bir kategori ("Renk") veya bozuk JSON döndürür | Kayıt "Manuel inceleme" gerekçesiyle istisna kuyruğuna düşer (bkz. açık soru S5) | N | FR-06, NFR-05 | Çalıştırılmadı |

### US-04: Rutin talebin otomatik onaylanması

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-13 | Tüm kurallar sağlanıyor | Teslimden 5 gün sonra; uygun kategori; istisna yok; güven 0,92 | 60 sn içinde "Onaylandı"; iade barkodu üretilir ve müşteriye iletilir | O | FR-07, FR-11, NFR-01 | Çalıştırılmadı |
| TC-14 | Süre aşımı | Teslimden 15 gün sonra | "R1: süre aşımı" gerekçesiyle istisna kuyruğu; otomatik red yok | N | FR-08 | Çalıştırılmadı |
| TC-15 | Düşük güven skoru | Diğer kurallar sağlanıyor; güven 0,65 | "R5: düşük güven" gerekçesiyle istisna kuyruğu | N | FR-08 | Çalıştırılmadı |

### US-05: İstisna kuyruğunun yönetimi

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-16 | İstisnai talebi onaylama | Kuyrukta "R4: kusur" gerekçeli talep; MH temsilcisi "Onayla"ya basar | "Onaylandı"; barkod üretilir; temsilci, zaman ve karar denetim kaydında | O | FR-09, FR-11, NFR-10 | Çalıştırılmadı |
| TC-17 | Gerekçesiz red | Gerekçe alanı boşken "Reddet" | Talep reddedilmez; "Red gerekçesi zorunludur" uyarısı | N | FR-09 | Çalıştırılmadı |
| TC-18 | Kategori düzeltme | LLM "Beklentiyi karşılamadı" atamış; temsilci "Kusurlu/hasarlı" yapar | Kategori güncellenir; düzeltme LLM doğruluk ölçümü için ayrıca kaydedilir | O | FR-09 | Çalıştırılmadı |
| TC-19 ✚ | Birden fazla kural sağlanmıyor | Teslimden 16 gün sonra ve güven 0,70 | Kuyrukta iki gerekçe birlikte görünür: "R1: süre aşımı" ve "R5: düşük güven" | N | FR-08 | Çalıştırılmadı |

### US-06: Depoda iade kontrolü

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-20 | Beklenen iadeler listesi | Onaylanmış ve kargoya verilmiş 40 iade | 40 iadenin tamamı iade numarası ve ürün bilgisiyle listelenir | O | FR-12 | Çalıştırılmadı |
| TC-21 | Barkod okutma ve uygun sonuç | Barkodlu iade paketi; tüm kriterler işaretlenir, "Uygun" | Kayıt ve kontrol listesi açılır; kayıt "Depo onayladı" durumuna geçer | O | FR-13 | Çalıştırılmadı |
| TC-22 | Fotoğrafsız "Uygun değil" | Gerekçe var, fotoğraf yok | Sonuç kaydedilmez; "Gerekçe ve fotoğraf zorunludur" uyarısı | N | FR-13 | Çalıştırılmadı |
| TC-23 | "Uygun değil" sonucunun aktarımı | Gerekçe ve fotoğrafla "Uygun değil" kaydedilir | "Depo reddi" gerekçesiyle istisna kuyruğu; ödeme tetiklenmez | N | FR-14 | Çalıştırılmadı |
| TC-24 ✚ | Tanınmayan barkod | Sistemde karşılığı olmayan barkod okutulur | "Kayıt bulunamadı" uyarısı; hiçbir kayıt değişmez | N | FR-13 | Çalıştırılmadı |

### US-07: Otomatik para iadesi

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-25 | Eşik altı ödeme | Tutar 650 TL; son 30 günde başka iade yok; depo "Uygun" | 15 dk içinde ödeme altyapısına iletilir; "Ödeme yapıldı" | O | FR-15, NFR-02 | Çalıştırılmadı |
| TC-26 | Depo onayı yok | Talep onaylı, paket depoya ulaşmamış | Ödeme tetiklenmez | N | FR-15 | Çalıştırılmadı |
| TC-27 ✚ | Mükerrer ödeme | Aynı paketin barkodu iki kez okutulup iki kez "Uygun" girilir | Yalnızca bir ödeme tetiklenir (bkz. açık soru S7) | N | FR-15 | Çalıştırılmadı |

### US-08: Eşik üstü ödemelerin onayı

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-28 | Yüksek tutar | Tutar 6.200 TL; depo "Uygun" | Ödeme tetiklenmez; finans onay kuyruğuna düşer | N | FR-16 | Çalıştırılmadı |
| TC-29 | Sık iade | Son 30 günde 2 tamamlanmış iade; yeni iade 400 TL | "Sık iade" gerekçesiyle finans onay kuyruğu | N | FR-16 | Çalıştırılmadı |
| TC-30 | Finans onayı | Finans kuyruğundaki talep onaylanır | Ödeme tetiklenir; onaylayan ve zaman denetim kaydında | O | FR-16, NFR-10 | Çalıştırılmadı |

### US-09: İade durumunun takibi

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-31 | Durum bildirimi | "Onaylandı" → "Depoya ulaştı" | 5 dk içinde e-posta ve SMS gönderilir | O | FR-17, NFR-03 | Çalıştırılmadı |
| TC-32 | Adım geçmişi | Kayıt "Alındı", "Onaylandı", "Depoya ulaştı" adımlarından geçmiş | Üç adım tarih ve saatleriyle sırayla gösterilir | O | FR-18 | Çalıştırılmadı |
| TC-33 | Red bildirimi | MH "Ürün kullanılmış" gerekçesiyle reddeder | Bildirimde gerekçe ve ürünün geri gönderileceği bilgisi yer alır | O | FR-17 | Çalıştırılmadı |

### US-10: İade nedeni raporu

| TC | Senaryo | Ön koşul ve test verisi | Beklenen sonuç | Tür | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-34 | Neden dağılımı | Bir ürün için seçilen ayda 120 iade kaydı | Altı kategorinin adet ve yüzde dağılımı; adetler toplamı 120, yüzdeler toplamı %100 | O | FR-19 | Çalıştırılmadı |
| TC-35 | Raporda kişisel veri yok | Rapor açılır ve dışa aktarılır | Ekranda ve dışa aktarılan dosyada müşteri adı, iletişim bilgisi veya açıklamanın tam metni yoktur | N | FR-19, NFR-07 | Çalıştırılmadı |

## 7.3 Kural ve Sınır Değer Testleri

Hatalar en sık eşik değerlerinde çıkar: "≤ 14" yerine "< 14" yazmak gibi tek karakterlik bir hata, ancak tam sınırdaki değerle test edildiğinde görülür. Bu yüzden her eşiğin iki yanı ayrı ayrı test edilir. Tablolardaki diğer koşulların tümü sağlanmış kabul edilir.

| TC | Kural | Test verisi | Beklenen sonuç | Sınırın diğer yanı | Gereksinim | Durum |
|---|---|---|---|---|---|---|
| TC-36 | R1: ≤ 14 gün | Teslimden 14 gün sonra talep | Otomatik onay | TC-14 (15. gün) | FR-07, BR-01 | Çalıştırılmadı |
| TC-37 | R2: hijyen ürünü | Ambalajı açılmış mayo | "R2" gerekçesiyle istisna kuyruğu; otomatik red yok | TC-13 (uygun kategori) | FR-08, BR-03, BR-05 | Çalıştırılmadı |
| TC-38 | R3: adet | Siparişte 2 adet, e-postada 3 adet iade | "R3" gerekçesiyle istisna kuyruğu | TC-05 (adet uygun) | FR-08 | Çalıştırılmadı |
| TC-39 | R3: daha önce iade | Aynı ürün için önceki iade "Ödeme yapıldı" durumunda | "R3" gerekçesiyle istisna kuyruğu | TC-01 (ilk iade) | FR-08 | Çalıştırılmadı |
| TC-40 | R5: güven ≥ 0,80 | Güven skoru tam 0,80 | Otomatik onay | TC-41 | FR-07 | Çalıştırılmadı |
| TC-41 | R5: güven ≥ 0,80 | Güven skoru 0,79 | "R5" gerekçesiyle istisna kuyruğu | TC-40 | FR-08, BR-06 | Çalıştırılmadı |
| TC-42 | BR-07: tutar < 5.000 TL | Tutar 4.999,99 TL | Ödeme otomatik tetiklenir | TC-43 | FR-15 | Çalıştırılmadı |
| TC-43 | BR-07: tutar ≥ 5.000 TL | Tutar 5.000,00 TL | Finans onay kuyruğu | TC-42 | FR-16, BR-07 | Çalıştırılmadı |
| TC-44 | BR-07: 30 günde 2. iade | Son 30 günde 1 tamamlanmış iade; tutar 400 TL | Ödeme otomatik tetiklenir | TC-29 (3. iade) | FR-15 | Çalıştırılmadı |
| TC-45 | BR-07: 30 günlük pencere | 2 tamamlanmış iadeden biri 31 gün önce; tutar 400 TL | Ödeme otomatik tetiklenir (pencerede yalnızca 1 iade var) | TC-29 | FR-15, BR-07 | Çalıştırılmadı |

## 7.4 Fonksiyonel Olmayan Gereksinim Testleri

| TC | Gereksinim | Yöntem | Kabul ölçütü | Durum |
|---|---|---|---|---|
| TC-46 | NFR-01, NFR-02, NFR-03 | Normal yükte (günde ~100 talep) bir haftalık test verisi işlenir; süreler kayıt zaman damgalarından ölçülür | İsteklerin %95'inde onay/kuyruk ≤ 60 sn; ödeme ≤ 15 dk; bildirim ≤ 5 dk | Çalıştırılmadı |
| TC-47 | NFR-04 | Yük testi: kampanya günü profili, günde 300 talep, en yoğun saatte 60 talep | TC-46'daki üç süre hedefi korunur; kayıp veya mükerrer kayıt yok | Çalıştırılmadı |
| TC-48 | NFR-05 | LLM servisi 1 saat kapalıyken 50 talep gönderilir; ardından servis açılır | 50 talebin tamamı "Manuel inceleme" ile kuyrukta; servis açıldıktan sonra gelen talepler normal akışta | Çalıştırılmadı |
| TC-49 | NFR-07 | Farklı biçimlerde kişisel veri içeren 50 açıklama (telefon: 0532…, +90…, boşluklu; e-posta; adres; 16 haneli kart no) gönderilir | LLM'e giden metinlerde maskelenmemiş kişisel veri sayısı **0** | Çalıştırılmadı |
| TC-50 | NFR-09 | Rol × işlem matrisi: her rol, [5.3](05-brd.md#53-kullanıcı-rolleri)'te yetkisi olmayan işlemleri dener (ör. depo görevlisi finans onayı, kategori uzmanı tek iade kaydını açma) | Tüm yetkisiz denemeler engellenir ve kaydedilir | Çalıştırılmadı |
| TC-51 | NFR-10 | Otomatik onay, MH reddi, depo sonucu ve finans onayı birer kez yapılır | Her kararda karar veren (kural/kullanıcı), zaman, gerekçe, varsa LLM çıktısı ve model sürümü dolu | Çalıştırılmadı |
| TC-52 | NFR-11 | Etiketli değerlendirme seti ([7.4.1](#741-llm-değerlendirme-seti)) | Sınıflandırma doğruluğu ≥ %90 | Çalıştırılmadı |
| TC-53 | NFR-12 | Etiketli değerlendirme seti ([7.4.1](#741-llm-değerlendirme-seti)) | İstisna tespitinde duyarlılık (recall) ≥ %95 | Çalıştırılmadı |
| TC-54 | NFR-13 | Mobil tarayıcıda form doldurma; otomatik erişilebilirlik taraması ve ekran okuyucuyla elle kontrol | Form ≤ 3 adımda tamamlanır; WCAG 2.1 AA ihlali yok | Çalıştırılmadı |

**Test senaryosuyla doğrulanamayan gereksinimler:**

- **NFR-06 (%99,5 erişilebilirlik):** Bu hedef test ortamında değil, canlı ortamda izleme ile ölçülür. Kabul, ilk ayın erişilebilirlik raporuna göre verilir.
- **NFR-08 (KVKK onayı):** Bu bir yazılım davranışı değil, belge koşuludur. Devreye alma kontrol listesinde "KVKK sorumlusunun yazılı onayı alındı" maddesiyle doğrulanır.

### 7.4.1 LLM Değerlendirme Seti

Kurallarla çalışan bir yazılım her seferinde aynı sonucu verir; LLM ise olasılıksal çalışır. Bu yüzden LLM tek tek örneklerle değil, etiketli bir veri setinde ölçülen oranlarla test edilir.

| Konu | Karar | Neden |
|---|---|---|
| Kaynak | AS-IS dönemindeki iade e-postalarından alınmış, anonimleştirilmiş açıklamalar | Gerçek müşteri dili, sentetik metinden daha zordur; ölçüm gerçekçi olur |
| Büyüklük | 500 açıklama, gerçek neden dağılımında ([varsayımlar](../varsayimlar.md), "İade nedenleri dağılımı") + 100 ek istisna örneği (kusur, hasar, şikâyet, yasal tehdit) | Doğal dağılımda yalnızca ~60 kusur örneği olur; %95 duyarlılık bu kadar az örnekle güvenilir ölçülemez |
| Hangi ölçüm hangi alt kümede? | Doğruluk (NFR-11) yalnızca doğal dağılımlı 500 örnekte; duyarlılık (NFR-12) tüm istisna örneklerinde (~160) | Ek istisna örnekleri doğruluk ölçümüne katılırsa sonuç gerçek dağılımı yansıtmaz |
| Etiketleme | İki MH temsilcisi birbirinden bağımsız etiketler; anlaşmazlıkları MH ekip lideri çözer | Tek kişinin etiketi hatalı olabilir; anlaşmazlık oranı görevin zorluğunu da gösterir |
| Raporlama | Toplam doğruluğun yanında kategori bazında doğruluk ve karışıklık matrisi | %90 toplam doğruluk, küçük bir kategorideki (ör. "Yanlış ürün") kötü sonucu gizleyebilir |
| Ayrım | Bu set prompt geliştirirken kullanılmaz | Geliştirmede görülen örneklerle ölçüm yapılırsa sonuç olduğundan iyi çıkar |
| Tekrar | Model sürümü veya prompt her değiştiğinde set yeniden koşulur | LLM'in davranışı sürüm değişince sessizce değişebilir |

Setin hazırlanması NFR-08 kapsamındaki KVKK onayına bağlıdır; anonimleştirme, NFR-07 maskeleme kuralları esas alınarak yapılır.

## 7.5 Uçtan Uca Senaryolar

Uçtan uca senaryolar tek tek doğru çalışan parçaların birlikte de doğru çalıştığını gösterir. Bunlar aynı zamanda UAT'ta kullanıcıların izleyeceği senaryoların taslağıdır.

### E2E-01: Rutin iade (mutlu yol)

**Kapsar:** US-01, US-03, US-04, US-06, US-07, US-09 · **Test verisi:** 8 gün önce teslim edilmiş, 450 TL'lik 1 tişört; müşterinin son 30 günde başka iadesi yok.

| # | Aktör | İşlem | Beklenen sonuç |
|---|---|---|---|
| 1 | Müşteri | Siparişlerim → "İade et"; neden "Beden/kalıp", açıklama "Küçük geldi" | İade kaydı oluşur; durum "Alındı"; bildirim gider |
| 2 | Sistem | Açıklamayı maskeleyip sınıflandırır | "Beden/kalıp", istisna yok, güven ≥ 0,80 |
| 3 | Sistem | R1–R5 kurallarını çalıştırır | 60 sn içinde "Onaylandı"; barkod üretilir; bildirim gider |
| 4 | Kargo (simüle) | Paket kargoya verilir | İade, depo "Beklenen iadeler" listesinde |
| 5 | Depo görevlisi | Barkodu okutur, kriterleri işaretler, "Uygun" | "Depo onayladı"; "Depoya ulaştı" bildirimi gider |
| 6 | Sistem | BR-07 kontrolünü yapar (450 TL, ilk iade) | 15 dk içinde ödeme tetiklenir; "Ödeme yapıldı" bildirimi gider |
| 7 | Müşteri | İade detayını açar | Tüm adımlar tarih ve saatleriyle sırayla görünür |
| 8 | Test ekibi | Denetim kaydını inceler | Otomatik onay, depo sonucu ve ödeme kararları eksiksiz kayıtlı |

### E2E-02: E-postayla gelen, kusurlu, yüksek tutarlı iade

**Kapsar:** US-02, US-03, US-05, US-06, US-08, US-09 · **Test verisi:** 3 gün önce teslim edilmiş, 5.400 TL'lik mont (S-2045).

| # | Aktör | İşlem | Beklenen sonuç |
|---|---|---|---|
| 1 | Müşteri | E-posta: "S-2045 numaralı siparişimdeki montun fermuarı ilk gün bozuldu. Tel: 0532 000 00 00" | E-posta ayrıştırılır; kaynağı "e-posta" olan iade kaydı oluşur |
| 2 | Sistem | Maskeler ve sınıflandırır | LLM'e giden metinde telefon maskeli; "Kusurlu/hasarlı", istisna türü "kusur" |
| 3 | Sistem | R1–R5 kurallarını çalıştırır | R4 sağlanmaz; "R4: kusur" ile istisna kuyruğu; durum "İncelemede"; bildirim gider |
| 4 | MH temsilcisi | Talebi inceler, "Onayla" | "Onaylandı"; barkod üretilir; karar denetim kaydında |
| 5 | Depo görevlisi | Barkodu okutur, "Uygun" (kusur doğrulandı) | "Depo onayladı"; bildirim gider |
| 6 | Sistem | BR-07 kontrolünü yapar (5.400 TL) | Ödeme tetiklenmez; finans onay kuyruğuna düşer |
| 7 | Finans uzmanı | Talebi onaylar | Ödeme tetiklenir; "Ödeme yapıldı" bildirimi gider; onay denetim kaydında |

### E2E-03: Depoda uygun bulunmayan iade

**Kapsar:** US-04, US-05, US-06, US-09 · **Test verisi:** Otomatik onaylanmış, 900 TL'lik ayakkabı; ürün kullanılmış olarak gelir.

| # | Aktör | İşlem | Beklenen sonuç |
|---|---|---|---|
| 1 | Depo görevlisi | Barkodu okutur; gerekçe "Taban aşınmış, kullanılmış" ve fotoğrafla "Uygun değil" | "Depo reddi" ile istisna kuyruğu; ödeme tetiklenmez |
| 2 | MH temsilcisi | Fotoğrafı inceler; "Ürün kullanılmış" gerekçesiyle "Reddet" | "Reddedildi"; karar ve gerekçe denetim kaydında |
| 3 | Sistem | Red bildirimi gönderir | Bildirimde gerekçe ve ürünün geri gönderileceği bilgisi var |
| 4 | Test ekibi | Ödeme altyapısını kontrol eder | Bu iade için hiçbir ödeme isteği yok |

## 7.6 Test Tasarımında Ortaya Çıkan Açık Sorular

Bir gereksinim için test yazılamıyorsa veya beklenen sonuç yazılırken tereddüt ediliyorsa, gereksinim yeterince net değildir. Aşağıdaki sorular bu şekilde ortaya çıkmıştır. Yanıtları BRD'nin bir sonraki sürümüne işlenecek ve ilgili testlerin beklenen sonuçları kesinleşecektir.

| # | Soru | Neden önemli? | Etkilenen testler | Muhatap |
|---|---|---|---|---|
| S1 | "Teslimden itibaren 14 gün" nasıl sayılır? Teslim günü dahil mi, takvim günü mü, saat bazlı mı? | Sınırdaki bir talep bir yorumda onaylanır, diğerinde istisnaya düşer; yasal süreyle uyumsuzluk şikâyete yol açar | TC-14, TC-36 | Hukuk, operasyon müdürü |
| S2 | BR-07'deki "30 gün içindeki 3. iade" sayılırken reddedilen veya devam eden iadeler de sayılır mı? 30 gün talep tarihinden mi, ödeme tarihinden mi sayılır? | Kural geniş yorumlanırsa finans kuyruğu gereksiz dolar; dar yorumlanırsa şüpheli işlemler kaçar | TC-29, TC-44, TC-45 | Finans |
| S3 | 5.000 TL eşiği neye uygulanır: tek ürünün bedeline mi, aynı talepteki ürünlerin toplamına mı, kargo ücreti dahil mi? | Birden çok ürün içeren talepler eşiği bölerek aşabilir | TC-42, TC-43 | Finans |
| S4 | E-postadaki sipariş numarası, e-postayı gönderen adrese ait bir siparişe değilse ne olur? | Başkasının siparişi için iade açılabilir; bu bir güvenlik ve dolandırıcılık riskidir | TC-05, TC-07 | MH, bilgi güvenliği |
| S5 | LLM erişilemez değil ama geçersiz çıktı (tanımsız kategori, bozuk JSON) döndürürse ne olur? | NFR-05 yalnızca erişim kesintisini tanımlar; testte "manuel inceleme" varsayılmıştır | TC-12 | Ürün sahibi, yazılım ekibi |
| S6 | Maskelenecek alanlara TC kimlik no ve IBAN eklenmeli mi? | Müşteriler para iadesi için açıklamaya IBAN yazabilir; NFR-07 listesinde yok | TC-10, TC-49 | KVKK sorumlusu |
| S7 | Aynı iade için birden fazla ödeme tetiklenmesini engelleyen açık bir gereksinim gerekli mi? | Barkod iki kez okutulursa çift ödeme riski var; testte "tek ödeme" varsayılmıştır | TC-27 | Finans, yazılım ekibi |
| S8 | Finans kuyruğunda bekleyen ödemeler için BR-02'deki 14 günlük yasal süre nasıl izlenir? | Otomatik ödemelerde risk yok; ancak finans onayında bekleyen bir ödeme yasal süreyi aşabilir ve bunu gösteren bir uyarı tanımlı değil | — (gereksinim yok) | Finans, operasyon müdürü |

## 7.7 Bu Sürümde Test Edilmeyen Gereksinimler

FR-10, FR-20, FR-21 (Should) ve FR-22 (Could) [Bölüm 6](06-user-stories.md)'da backlog'a bırakıldığı için bu sürümde test edilmez. **FR-10'un etkisi:** Kural parametreleri ekrandan değiştirilemediği için 7.3'teki sınır testleri sabit değerlerle (14 gün, 0,80, 5.000 TL) tasarlanmıştır. FR-10 geliştirildiğinde bu testlere "parametre değişince sınır da kayar" senaryoları eklenmelidir.
