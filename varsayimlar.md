# Varsayımlar

Bu vaka çalışması **kurgusaldır**. Aşağıdaki sayılar gerçek bir şirketten alınmamıştır; sektörde makul kabul edilen aralıklar esas alınarak belirlenmiştir. Kazanım hesabı ([08-kpi-ve-kazanim.md](docs/08-kpi-ve-kazanim.md)) dahil tüm hesaplar bu tabloya dayanır; bir varsayım değişirse yalnızca bu dosya güncellenir.

## Şirket profili

| Kod | Varsayım | Değer | Not |
|---|---|---|---|
| V1 | Şirket | "Örnek Moda" (kurgusal) | Orta ölçekli, giyim ve aksesuar satan e-ticaret şirketi |
| V2 | Satış kanalları | Kendi web sitesi + mobil uygulama | Pazaryeri satışları kapsam dışı |
| V3 | Aylık sipariş adedi | 20.000 | |
| V4 | İade oranı | %15 | Giyimde sektör aralığı %15–25 |
| V5 | Aylık iade talebi | **3.000** | V3 × V4 |
| V6 | Ortalama iade tutarı | 650 TL | |

## Mevcut süreç (AS-IS)

| Kod | Varsayım | Değer | Not |
|---|---|---|---|
| V7 | Talepten para iadesine uçtan uca süre | 7–10 gün | Problem tanımındaki gözlem |
| V8 | Bu sürenin kargo kısmı | 2–3 gün | Şirketin doğrudan kontrolünde değil |
| V9 | İade başına ortalama e-posta yazışması | 4,5 | Talep, bilgi isteme, onay, "iadem nerede?" soruları |
| V10 | "İadem nerede?" e-postası oranı | Taleplerin %55'i en az bir kez soruyor | Soranlar ortalama 1,3 kez soruyor |
| V11 | Excel'e elle veri girişi hata oranı | %4 | Yanlış sipariş no, tutar vb. |

## Ekip

| Kod | Varsayım | Değer | Not |
|---|---|---|---|
| V12 | Müşteri hizmetleri | 10 kişi | Mesainin ~%55'i iade işleri (≈ 880 saat/ay) |
| V13 | Depo iade kabul | 3 kişi, tam zamanlı | ≈ 480 saat/ay |
| V14 | Finans (iade ödemeleri) | 1 kişi, mesainin ~%60'ı; haftada 2 toplu ödeme | ≈ 100 saat/ay |
| V15 | Personel başı aylık işveren maliyeti | 60.000 TL | Yalnızca hesaplama amaçlı |
| V16 | Aylık çalışma saati (kişi başı) | 160 saat | |
| V17 | Ödeme altyapısı tekil (anlık) iadeye izin veriyor mu? | Evet | Toplu ödeme teknik kısıt değil, alışkanlık ve kontrol yükünden kaynaklanıyor (Bölüm 1, açık soru 3) |

## İade başına iş süreleri (AS-IS)

Ekip kapasitesinin aylık 3.000 iadeyle tutarlı olduğunu göstermek için:

| Ekip | Adım | Süre | Sıklık | İade başına ortalama |
|---|---|---|---|---|
| MH | Talebi okuma, anlama | 3 dk | %100 | 3,0 dk |
| MH | Eksik bilgi isteme ve takibi | 4 dk | %35 | 1,4 dk |
| MH | Teslim tarihi kontrolü, Excel kaydı, iade kodu e-postası | 6 dk | %100 | 6,0 dk |
| MH | Depo sonucunu Excel'e işleme, finansa iletme | 2 dk | %100 | 2,0 dk |
| MH | Ödeme / red bildirimi | 2 dk | %100 | 2,0 dk |
| MH | "İadem nerede?" sorusunu yanıtlama | 5 dk | %55 × 1,3 | 3,6 dk |
| **MH toplam** | | | | **≈ 18 dk → 3.000 × 18 dk ≈ 900 saat/ay** (V12 ile uyumlu) |
| Depo | Paketi talep ile eşleştirme | 3 dk | %100 | 3 dk |
| Depo | Ürün kontrolü | 5 dk | %100 | 5 dk |
| Depo | Sonucu e-postayla bildirme | 2 dk | %100 | 2 dk |
| **Depo toplam** | | | | **10 dk → ≈ 500 saat/ay** (V13 ile uyumlu) |
| Finans | Excel–sipariş karşılaştırma ve ödeme girişi | 2 dk | %100 | **2 dk → ≈ 100 saat/ay** (V14 ile uyumlu) |

## Hedef süreç (TO-BE)

Bu değerler tasarım varsayımıdır; pilot uygulamada doğrulanmalıdır.

| Kod | Varsayım | Değer | Not |
|---|---|---|---|
| V18 | Otomatik onaylanan talep oranı | %80 | Kusurlu/hasarlı (%12), süre aşımı (~%3) ve LLM'in emin olmadığı (~%5) talepler istisna kuyruğuna düşer |
| V19 | TO-BE'de e-postayla gelmeye devam eden talep oranı | %15 | Geri kalanı iade formundan gelir |
| V20 | Finans onayı gerektiren ödeme eşiği | ≥ 5.000 TL veya aynı müşteriden 30 günde ≥ 3 iade | Şüpheli işlem kontrolü |
| V21 | LLM güven eşiği | 0,80 | Altındaki talepler insana gider |

## İade başına iş süreleri (TO-BE)

Kazanım hesabında ([Bölüm 8](docs/08-kpi-ve-kazanim.md)) kullanılır. Pilot uygulamada ölçülerek güncellenmelidir.

| Kod | Varsayım | Değer | Not |
|---|---|---|---|
| V22 | İstisna kuyruğundaki talep başına MH süresi | 10 dk | İnceleme, karar ve gerekirse müşteriyle iletişim. AS-IS'te bir talebin karara bağlanması da ≈ 10 dk sürüyor (okuma, eksik bilgi, kontrol ve kayıt); istisnalar daha karmaşık olsa da bilgiler artık tek ekranda geldiği için aynı süre varsayılmıştır |
| V23 | Depoda "uygun değil" bulunan iade oranı | %5 | MH takibi talep başına 5 dk; depoda fotoğraf ve gerekçe için +2 dk |
| V24 | TO-BE'de "iadem nerede?" diye soran müşteri oranı | %15 | H2 hedef değeri kullanılmıştır; soranlar ortalama 1,3 kez, soru başına 5 dk (AS-IS ile aynı) |
| V25 | Depoda iade başına süre | 6,5 dk | Barkod okutma 0,5 dk + ürün kontrolü 5 dk (değişmez) + sonuç girişi 1 dk |
| V26 | Finans onayına düşen ödeme oranı | %4 | Onay başına 5 dk; ayrıca otomatik ödemelerin günlük mutabakat kontrolü 15 dk × 22 iş günü |

## İade nedenleri dağılımı

| Neden | Oran |
|---|---|
| Beden/kalıp uymadı | %45 |
| Ürün beklentiyi karşılamadı / görselden farklı | %20 |
| Fikrini değiştirdi (cayma) | %10 |
| Kusurlu / hasarlı ürün | %12 |
| Yanlış ürün gönderildi | %8 |
| Diğer | %5 |

## Yasal çerçeve

| Kod | Kural | Kaynak |
|---|---|---|
| Y1 | Tüketici, teslimden itibaren 14 gün içinde gerekçesiz cayma hakkına sahiptir | Mesafeli Sözleşmeler Yönetmeliği |
| Y2 | Satıcı, cayma bildiriminin kendisine ulaştığı tarihten itibaren 14 gün içinde bedeli iade etmek zorundadır | Mesafeli Sözleşmeler Yönetmeliği |
| Y3 | Müşteri e-postaları ve kişisel veriler KVKK kapsamındadır; bir yapay zekâ servisine aktarılmaları bu kapsamda değerlendirilmelidir | 6698 sayılı KVKK |

> Not: Yasal maddeler vakanın gerçekçiliği için özetlenmiştir, hukuki görüş değildir.
