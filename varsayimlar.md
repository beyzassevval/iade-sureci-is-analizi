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
| V10 | "İadem nerede?" e-postası oranı | Taleplerin %55'i en az bir kez soruyor | |
| V11 | Excel'e elle veri girişi hata oranı | %4 | Yanlış sipariş no, tutar vb. |

## Ekip

| Kod | Varsayım | Değer | Not |
|---|---|---|---|
| V12 | Müşteri hizmetleri (iadelerle ilgilenen) | 4 kişi | Mesainin ~%60'ı iade işleri |
| V13 | Depo iade kabul | 2 kişi | |
| V14 | Finans (iade ödemeleri) | 1 kişi, haftada 2 toplu ödeme | |
| V15 | Personel başı aylık işveren maliyeti | 60.000 TL | Yalnızca hesaplama amaçlı |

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
