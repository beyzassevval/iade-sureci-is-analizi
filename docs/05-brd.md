# 5. İş Gereksinimleri Dokümanı (BRD)

> **Yaklaşım:** Gereksinimler [Bölüm 4](04-to-be-surec.md)'teki hedef süreçten türetilmiştir. Her gereksinim test edilebilir tek bir cümledir, bir kök nedene (KN) bağlıdır ve MoSCoW yöntemiyle önceliklendirilmiştir. Gereksinimlerin user story ve test senaryolarıyla bağlantısı [izlenebilirlik matrisinde](izlenebilirlik.md) tutulur.

| Doküman bilgisi | |
|---|---|
| Proje | İade Sürecinin Otomasyonu |
| Sürüm | 1.0 (taslak) |
| Sponsor | E-ticaret operasyon müdürü (P5) |
| Hazırlayan | İş analisti |

## 5.1 Amaç ve Kapsam

**Amaç:** İade sürecini tek bir sistem kaydı üzerinde yürütmek, rutin talepleri kurallarla otomatik onaylamak, serbest metin açıklamaları yapay zekâ ile sınıflandırmak ve müşteriye otomatik durum bildirimi sağlamak.

Kapsam içi ve kapsam dışı maddeler [Bölüm 1.4](01-paydas-ve-problem.md#14-kapsam)'tedir.

## 5.2 İş Hedefleri

| Kod | Hedef | Ölçüt |
|---|---|---|
| H1 | İade süresini kısaltmak | Paket depoya ulaştıktan sonra para iadesine kadar ≤ 2 iş günü |
| H2 | "İadem nerede?" yazışmalarını azaltmak | Taleplerin ≤ %15'i |
| H3 | Elle yapılan işi azaltmak | MH mesaisinin ≤ %25'i |
| H4 | İade nedenlerini raporlanabilir hale getirmek | Taleplerin %100'ü kategorize |

## 5.3 Kullanıcı Rolleri

| Rol | Paydaş | Sistemde yaptıkları |
|---|---|---|
| Müşteri | P1 | İade talebi oluşturur, durumu izler |
| MH temsilcisi | P2 | İstisna kuyruğunu yönetir, onay/red verir, sınıflandırmayı düzeltir |
| Depo görevlisi | P3 | Paketi okutur, kontrol sonucunu girer |
| Finans uzmanı | P4 | Eşik üstü ödemeleri onaylar |
| Operasyon yöneticisi | P5 | Panoları izler, kural parametrelerini günceller |
| Kategori uzmanı | P7 | İade nedeni raporlarını görür |

## 5.4 İş Kuralları

| Kod | Kural | Kaynak |
|---|---|---|
| BR-01 | Teslimden itibaren 14 gün içindeki talepler cayma hakkı kapsamındadır. | Y1 |
| BR-02 | Onaylanan iadenin bedeli, cayma bildiriminden itibaren en geç 14 gün içinde ödenir. | Y2 |
| BR-03 | Ambalajı açılmış hijyen ürünleri (iç giyim, mayo vb.) iade kapsamında değildir. | Şirket politikası |
| BR-04 | Bir talebin otomatik onaylanması için R1–R5 kurallarının tamamı sağlanmalıdır. | [Bölüm 4.3](04-to-be-surec.md#43-otomatik-onay-kuralları) |
| BR-05 | Hiçbir talep otomatik olarak reddedilmez; her red bir insan tarafından gerekçesiyle verilir. | Tasarım ilkesi |
| BR-06 | LLM çıktısı tek başına onay veya red gerekçesi olamaz. | Tasarım ilkesi |
| BR-07 | 5.000 TL ve üzeri ödemeler ile aynı müşterinin 30 gün içindeki 3. ve sonraki iadeleri finans onayından geçer. | V20 |
| BR-08 | İstisna kuyruğundaki talepler 4 iş saati içinde, depoya ulaşan paketler 1 iş günü içinde ele alınır. | Hizmet seviyesi hedefi |

## 5.5 Fonksiyonel Gereksinimler

**Öncelik:** M = Must (olmazsa olmaz), S = Should (olmalı), C = Could (olabilir)

### Talep girişi

| Kod | Gereksinim | Öncelik | KN | Paydaş |
|---|---|---|---|---|
| FR-01 | Sistem, müşterinin Siparişlerim sayfasından teslim edilmiş bir sipariş için ürün, adet, iade nedeni (listeden) ve isteğe bağlı açıklama girerek iade talebi oluşturmasına izin vermelidir. | M | KN2 | P1 |
| FR-02 | Sistem, zorunlu alanlar doldurulmadan iade talebinin gönderilmesine izin vermemelidir. | M | KN2 | P1, P2 |
| FR-03 | Sistem, ortak e-posta kutusuna gelen iade e-postalarından sipariş no, ürün, adet ve açıklamayı LLM ile ayrıştırmalıdır. | S | KN2 | P2 |
| FR-04 | Sistem, ayrıştırma sonucunda zorunlu bilgi eksikse veya sipariş eşleşmezse müşteriye otomatik olarak iade formu bağlantısı göndermelidir. | S | KN2 | P1, P2 |
| FR-05 | Sistem, her talep için sipariş kaydına bağlı, benzersiz numaralı tek bir iade kaydı oluşturmalıdır. | M | KN1 | Tümü |

### Sınıflandırma ve onay

| Kod | Gereksinim | Öncelik | KN | Paydaş |
|---|---|---|---|---|
| FR-06 | Sistem, müşteri açıklamasını LLM ile altı neden kategorisinden birine sınıflandırmalı; istisna işareti, istisna türü ve güven skoru üretmelidir. | M | KN2 | P2, P7 |
| FR-07 | Sistem, R1–R5 kurallarının tamamını sağlayan talepleri otomatik onaylamalıdır. | M | KN4 | P2, P5 |
| FR-08 | Sistem, kurallardan herhangi birini sağlamayan talebi, sağlanmayan kural(lar)ı göstererek MH istisna kuyruğuna aktarmalıdır. | M | KN4 | P2 |
| FR-09 | Sistem, MH temsilcisinin istisna kuyruğundaki talebi onaylamasına veya gerekçe girerek reddetmesine ve LLM'in atadığı kategoriyi düzeltmesine izin vermelidir. | M | KN4 | P2 |
| FR-10 | Sistem, operasyon yöneticisinin kural parametrelerini (gün sayısı, hariç kategoriler, tutar ve güven eşikleri) kod değişikliği gerektirmeden güncellemesine izin vermelidir. | S | KN4 | P5 |

### Kargo ve depo

| Kod | Gereksinim | Öncelik | KN | Paydaş |
|---|---|---|---|---|
| FR-11 | Sistem, onaylanan talep için iade kaydına bağlı bir iade barkodu / kargo kodu üretip müşteriye iletmelidir. | M | KN3 | P1, P3, P9 |
| FR-12 | Sistem, depoya onaylanmış ve yolda olan iadelerin listesini göstermelidir. | S | KN3 | P3 |
| FR-13 | Sistem, depo görevlisi barkodu okuttuğunda ilgili iade kaydını açmalı ve yazılı kontrol kriterlerine göre "uygun / uygun değil" sonucu girilmesine izin vermelidir; "uygun değil" sonucunda gerekçe ve fotoğraf zorunlu olmalıdır. | M | KN3, KN4 | P3 |
| FR-14 | Sistem, depo sonucu "uygun değil" olan talebi MH istisna kuyruğuna aktarmalıdır. | M | KN1 | P2, P3 |

### Ödeme

| Kod | Gereksinim | Öncelik | KN | Paydaş |
|---|---|---|---|---|
| FR-15 | Sistem, depo sonucu "uygun" olan ve BR-07 kapsamına girmeyen talep için para iadesini otomatik olarak tetiklemelidir. | M | KN1 | P1, P4 |
| FR-16 | Sistem, BR-07 kapsamındaki ödemeleri finans onay kuyruğuna aktarmalı ve onay sonrasında ödemeyi tetiklemelidir. | M | KN1 | P4 |

### Bildirim ve takip

| Kod | Gereksinim | Öncelik | KN | Paydaş |
|---|---|---|---|---|
| FR-17 | Sistem, iade kaydının durumu değiştiğinde (alındı, onaylandı, incelemede, depoya ulaştı, ödeme yapıldı, reddedildi) müşteriye e-posta ve SMS ile bildirim göndermelidir. | M | KN1 | P1, P2 |
| FR-18 | Sistem, müşterinin Siparişlerim sayfasında iade durumunu ve tarihli adım geçmişini görmesini sağlamalıdır. | M | KN1 | P1 |

### Raporlama

| Kod | Gereksinim | Öncelik | KN | Paydaş |
|---|---|---|---|---|
| FR-19 | Sistem, ürün ve kategori bazında iade nedeni dağılımını gösteren bir rapor sunmalıdır. | S | KN2 | P7 |
| FR-20 | Sistem, kuyruk uzunluklarını, SLA ihlallerini ve adım bazında ortalama süreleri gösteren bir operasyon panosu sunmalıdır. | S | KN4 | P5 |
| FR-21 | Sistem, MH düzeltmelerine dayanarak LLM sınıflandırma doğruluğunu haftalık raporlamalıdır. | S | KN2 | P5 |
| FR-22 | Sistem, MH temsilcilerinin istisnai talepler için hazır yanıt şablonları kullanmasına izin verebilir. | C | KN4 | P2 |

## 5.6 Fonksiyonel Olmayan Gereksinimler

| Kod | Kategori | Gereksinim | Öncelik |
|---|---|---|---|
| NFR-01 | Performans | Talebin gönderilmesinden otomatik onay veya istisna kuyruğuna düşmesine kadar geçen süre, isteklerin %95'inde ≤ 60 saniye olmalıdır. | M |
| NFR-02 | Performans | Depo "uygun" sonucunu girdikten sonra ödeme ≤ 15 dakika içinde tetiklenmelidir. | M |
| NFR-03 | Performans | Durum bildirimleri, durum değişikliğinden sonra ≤ 5 dakika içinde gönderilmelidir. | S |
| NFR-04 | Kapasite | Sistem, kampanya dönemlerinde normalin 3 katı yükü (günde ~300 talep) performans hedeflerini koruyarak işleyebilmelidir. | M |
| NFR-05 | Dayanıklılık | LLM servisine erişilemediğinde talepler kaybolmamalı, istisna kuyruğuna "manuel inceleme" olarak düşmelidir. | M |
| NFR-06 | Erişilebilirlik | Sistem mesai saatlerinde %99,5 erişilebilir olmalıdır. | S |
| NFR-07 | Güvenlik / KVKK | Ad, telefon, e-posta, adres ve ödeme bilgileri LLM servisine gönderilmeden önce maskelenmelidir. | M |
| NFR-08 | Güvenlik / KVKK | LLM servis sağlayıcısının kullanımı ve olası yurt dışı veri aktarımı, devreye almadan önce KVKK sorumlusu tarafından onaylanmalıdır. | M |
| NFR-09 | Güvenlik | Sistem rol bazlı yetkilendirme uygulamalıdır; her rol yalnızca 5.3'te tanımlanan işlemleri yapabilmelidir. | M |
| NFR-10 | Denetlenebilirlik | Her onay, red ve ödeme kararı; kararı veren (kural, kullanıcı), zaman, gerekçe ve varsa LLM çıktısı ile model sürümü kaydedilmelidir. | M |
| NFR-11 | Yapay zekâ kalitesi | LLM iade nedeni sınıflandırma doğruluğu, etiketli test setinde ≥ %90 olmalıdır. | M |
| NFR-12 | Yapay zekâ kalitesi | LLM istisna tespitinde duyarlılık (recall) ≥ %95 olmalıdır. Kusurlu bir ürünü kaçırmak, yanlış alarmdan daha maliyetlidir. | M |
| NFR-13 | Kullanılabilirlik | İade formu mobilde en fazla 3 adımda tamamlanabilmeli ve WCAG 2.1 AA erişilebilirlik ölçütlerini karşılamalıdır. | S |

## 5.7 Bu Fazda Yapılmayacaklar (Won't)

| Madde | Gerekçe |
|---|---|
| Değişim (başka beden gönderme) | Stok rezervasyonu gerektiriyor; Faz 2 |
| Depo fotoğrafının yapay zekâ ile analizi | Önce sınıflandırma doğruluğu kanıtlanmalı; Faz 2 |
| LLM ile müşteriye yanıt taslağı üretme | Müşteriyle doğrudan iletişimde risk; Faz 2'de değerlendirilecek |
| Pazaryeri iadeleri | Her pazaryerinin kendi iade süreci var; kapsam dışı |

## 5.8 Varsayımlar, Bağımlılıklar ve Kısıtlar

| Tür | Madde |
|---|---|
| Varsayım | Ödeme altyapısı tekil iadeyi destekler ([V17](../varsayimlar.md)). |
| Varsayım | Taleplerin ~%80'i otomatik onay kurallarını sağlar ([V18](../varsayimlar.md)); pilotta doğrulanacak. |
| Bağımlılık | Kargo firmasının iade barkodu üretimi için API sunması. |
| Bağımlılık | Sipariş sistemi, ürün kataloğu ve ödeme altyapısına API erişimi. |
| Bağımlılık | İade kabul kriterlerinin ve kuralların iş birimi tarafından yazılı hale getirilmesi (KN4). |
| Kısıt | Yasal iade süreleri (BR-01, BR-02) değiştirilemez. |
| Kısıt | LLM'e kişisel veri gönderilemez (NFR-07). |

## 5.9 Riskler

| Risk | Olasılık | Etki | Önlem |
|---|---|---|---|
| LLM kusurlu ürün talebini rutin sınıflandırır | Orta | Yüksek | Güven eşiği, recall hedefi (NFR-12), depo kontrolü ikinci bariyer |
| Otomatik onay ve anında ödeme kötüye kullanılır (sahte iade) | Düşük | Orta | BR-07 eşikleri, ödeme yalnızca depo kontrolünden sonra |
| Müşteriler e-posta alışkanlığını sürdürür | Yüksek | Düşük | E-posta kanalı açık; LLM ayrıştırma + form bağlantısı |
| Ekip yeni sürece direnç gösterir | Orta | Orta | MH ve depo ekibi TO-BE tasarımına ve kabul testlerine dahil edilir |
| Kuralların yazılı hale getirilmesi gecikir | Orta | Yüksek | Projenin ilk iş paketi olarak planlanır |

## 5.10 Onay

| Rol | Ad | Tarih | Onay |
|---|---|---|---|
| Sponsor (P5) | | | ☐ |
| Müşteri hizmetleri yöneticisi (P2) | | | ☐ |
| Depo sorumlusu (P3) | | | ☐ |
| Finans (P4) | | | ☐ |
| KVKK sorumlusu (P8) | | | ☐ |
| Yazılım ekibi lideri (P6) | | | ☐ |
