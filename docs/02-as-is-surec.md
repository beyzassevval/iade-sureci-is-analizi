# 2. Mevcut Durum (AS-IS) Süreç Modeli

> **Yaklaşım:** Süreci "olması gerektiği gibi" değil, **bugün gerçekte işlediği gibi** modelliyoruz: döngüler, elle kontroller ve bekleme noktaları dahil. Kulvarlar (swimlane) departmanları gösterir; bir kulvardan diğerine geçen her ok, bugün bir e-posta ve bir bekleme anlamına gelir.

## 2.1 Notasyon

Diyagram BPMN mantığıyla çizilmiştir. Mermaid'de BPMN havuzu bulunmadığından kulvarlar `subgraph` ile gösterilmiştir.

| Şekil | BPMN karşılığı |
|---|---|
| `(( ))` daire | Başlangıç olayı |
| `((( )))` çift daire | Bitiş olayı |
| `[ ]` dikdörtgen | Görev (task) |
| `{ }` eşkenar dörtgen | Karar kapısı (exclusive gateway) |
| Turuncu kutu | Bekleme / değer katmayan adım |

## 2.2 Ana Süreç

```mermaid
flowchart TB
    subgraph MUS["Müşteri"]
        M1(("Başla"))
        M2["İade talebini<br/>e-postayla gönderir"]
        M3["Eksik bilgiyi<br/>e-postayla iletir"]
        M4["Ürünü paketler,<br/>kargoya verir"]
        M5((("İade<br/>tamamlandı")))
        M6((("İade<br/>reddedildi")))
    end

    subgraph MH["Müşteri Hizmetleri"]
        MH1["E-posta kutusunda<br/>sırasını bekler"]
        MH2{"Bilgiler<br/>eksiksiz mi?"}
        MH3["Eksik bilgiyi<br/>e-postayla ister"]
        MH4["Sipariş panelinden<br/>teslim tarihini kontrol eder"]
        MH5{"14 gün<br/>içinde mi?"}
        MH6["Excel'e işler, iade kodu<br/>ve adresi e-postayla gönderir"]
        MH7["Excel'i günceller,<br/>finansa e-posta atar"]
        MH8["Red e-postası gönderir"]
        MH9["Ödeme yapıldı<br/>e-postası gönderir"]
    end

    subgraph DEP["Depo"]
        D1["Paketi teslim alır"]
        D2["Paketi talep ile eşleştirir<br/>(Excel'de arar, MH'ye sorar)"]
        D3["Ürünü kontrol eder"]
        D4{"İade koşullarına<br/>uygun mu?"}
        D5["Onayı e-postayla<br/>MH'ye bildirir"]
        D6["Red gerekçesini<br/>e-postayla MH'ye bildirir"]
    end

    subgraph FIN["Finans"]
        F1["Toplu ödeme gününü<br/>bekler (Salı / Cuma)"]
        F2["Excel satırını siparişle<br/>elle karşılaştırır"]
        F3["Ödeme talimatı verir"]
    end

    M1 --> M2 --> MH1 --> MH2
    MH2 -- Hayır --> MH3 --> M3 --> MH1
    MH2 -- Evet --> MH4 --> MH5
    MH5 -- Hayır --> MH8
    MH5 -- Evet --> MH6 --> M4
    M4 -- "kargo 2-3 gün" --> D1 --> D2 --> D3 --> D4
    D4 -- Evet --> D5 --> MH7 --> F1 --> F2 --> F3 --> MH9 --> M5
    D4 -- Hayır --> D6 --> MH8 --> M6

    classDef bekleme fill:#fde2c4,stroke:#d9822b,color:#000
    class MH1,MH3,D2,F1,F2 bekleme
```

## 2.3 Paralel Akış: "İadem nerede?" Soruları

Müşteri süreç boyunca durumunu hiçbir yerden göremez. Taleplerin ~%55'inde müşteri en az bir kez e-postayla durum sorar. Bu sorular ana sürece eklenen, değer katmayan bir iş yüküdür.

```mermaid
flowchart LR
    subgraph MUS["Müşteri"]
        Q1(("Bilgi<br/>alamadı"))
        Q2["'İadem nerede?'<br/>e-postası atar"]
        Q6((("Yanıt<br/>aldı")))
    end
    subgraph MH["Müşteri Hizmetleri"]
        Q3["Excel'de talebi arar"]
        Q4{"Güncel durum<br/>Excel'de var mı?"}
        Q5["Depoya veya finansa<br/>e-postayla sorar"]
        Q7["Müşteriye yanıt yazar"]
    end
    Q1 --> Q2 --> Q3 --> Q4
    Q4 -- Evet --> Q7
    Q4 -- Hayır --> Q5 --> Q7
    Q7 --> Q6

    classDef bekleme fill:#fde2c4,stroke:#d9822b,color:#000
    class Q2,Q3,Q4,Q5,Q7 bekleme
```

## 2.4 Adım Süreleri

Süreler tipik değerlerdir; iş sürelerinin ekip kapasitesiyle tutarlılığı [varsayımlar](../varsayimlar.md) dosyasındaki "İade başına iş süreleri" tablosunda gösterilmiştir. Süreç gün cinsinden ölçülür; dakika cinsinden "iş" süresi, gün cinsinden "bekleme" süresinin yanında çok küçük kalır.

| # | Adım | Kulvar | İş süresi | Bekleme süresi | Değer katıyor mu? |
|---|---|---|---|---|---|
| A | Talep e-posta kutusunda sırasını bekler, sonra okunur | MH | 3 dk | 1 gün | Hayır |
| B | Eksik bilgi döngüsü (taleplerin ~%35'i) | MH ↔ Müşteri | 4 dk | +1,5 gün | Hayır |
| C | Teslim tarihini kontrol, Excel'e kayıt, iade kodu gönderimi | MH | 6 dk | — | Kısmen (kontrol gerekli, elle giriş gereksiz) |
| D | Müşterinin kargoya vermesi + kargo | Müşteri / Kargo | — | 2,5 gün | Kapsam dışı |
| E | Paketi talep ile eşleştirme | Depo | 3 dk | 1,5 gün | Hayır |
| F | Ürün kontrolü | Depo | 5 dk | — | **Evet** |
| G | Sonucun MH'ye, oradan finansa iletilmesi | Depo → MH → Finans | 4 dk | 1 gün | Hayır |
| H | Toplu ödeme gününü bekleme + Excel'i elle karşılaştırma | Finans | 2 dk | 2 gün | Hayır |
| I | Ödeme talimatı ve müşteriye bildirim | Finans / MH | 2 dk | — | **Evet** |

**Toplam süre:**

| | Süre |
|---|---|
| Eksik bilgi döngüsü olmayan talep (A+C+D+E+G+H) | ~8 gün |
| Eksik bilgi döngüsü olan talep (+B) | ~9,5 gün |
| Kargo hariç (şirketin kontrolündeki kısım) | **5,5–7 gün** |
| Toplam iş süresi (tüm ekipler, "iadem nerede?" hariç) | **~30 dakika** |

> Bankanın ödemeyi müşterinin kartına yansıtma süresi (1–3 gün) sürecin dışında tutulmuştur.

## 2.5 Kullanılan Sistemler

| Sistem | Kim kullanıyor | Sorun |
|---|---|---|
| Ortak e-posta kutusu | MH | Talepler serbest metin; önceliklendirme ve atama yok |
| Excel (paylaşılan dosya) | MH, Depo, Finans | Tek doğru kaynak değil; elle giriş (~%4 hata); aynı anda düzenleme çakışmaları |
| Sipariş yönetim paneli | MH, Finans | Excel ile entegre değil; bilgiler iki yerde tutuluyor |
| Ödeme / banka paneli | Finans | Ödemeler haftada iki kez toplu giriliyor |

## 2.6 Gözlemler

Bölüm 3'te analiz edilecek:

1. Sürenin büyük kısmı **bekleme**: toplam iş süresi ~30 dakika, ama şirketin kontrolündeki süre 5,5–7 gün.
2. **Dört departmanlar arası geçişin** her biri e-postayla yapılıyor ve her biri en az yarım gün gecikme ekliyor.
3. **Excel tek doğru kaynak değil**: depo paketi eşleştiremiyor, finans satırları yeniden kontrol ediyor, MH müşteriye durum bildirmek için başkasına sormak zorunda kalıyor.
4. **Müşteri durumu göremiyor**, bu yüzden "iadem nerede?" soruları ekibin iş yükünü artırıyor.
5. **İade nedeni serbest metin** olarak kalıyor; kategori ekibine raporlanabilir bir veri çıkmıyor.
