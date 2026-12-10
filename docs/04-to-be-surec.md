# 4. Hedef Durum (TO-BE) Süreç Modeli

> **Yaklaşım:** Her değişiklik [Bölüm 3](03-kok-neden-analizi.md)'teki bir kök nedene bağlanır. Otomasyon üç türe ayrılır: **kural tabanlı otomasyon** (belirsizlik yoksa), **yapay zekâ / LLM** (serbest metin gibi belirsiz girdiler için) ve **insan** (istisnalar ve fiziksel kontrol). Tasarım ilkesi: **LLM karar vermez; sınıflandırır ve yönlendirir.** Onay kararını kurallar ya da insan verir.

## 4.1 Temel Tasarım Kararları

| # | Karar | Seçilen yaklaşım | Kök neden |
|---|---|---|---|
| K1 | Talep girişi | Ana kanal: Siparişlerim'deki yapılandırılmış iade formu. E-postayla gelen talepler LLM ile ayrıştırılıp aynı kayda dönüştürülür. | KN2 |
| K2 | Onay | Yazılı kuralları sağlayan ve istisna işareti taşımayan talepler otomatik onaylanır; diğerleri müşteri hizmetlerinin istisna kuyruğuna düşer. | KN4 |
| K3 | Talep–paket bağı | Onayla birlikte talebe bağlı iade barkodu / kargo kodu üretilir; depo gelecek paketleri önceden görür. | KN3 |
| K4 | Para iadesi | Depo ürünü "uygun" işaretlediği anda ödeme otomatik tetiklenir. Finans yalnızca eşik üstü veya şüpheli ödemeleri onaylar. | KN1 |
| K5 | Tek kayıt ve bildirim | Tüm adımlar sipariş sistemine bağlı tek bir iade kaydında tutulur; her durum değişiminde müşteriye otomatik bildirim gider. | KN1 |
| K6 | LLM kullanımı | (1) E-postadan bilgi ayrıştırma, (2) iade nedeni sınıflandırma, (3) istisna/aciliyet tespiti. Müşteri verisi maskelenerek gönderilir. | KN2 |

## 4.2 Hedef Süreç Diyagramı

```mermaid
flowchart TB
    subgraph MUS["Müşteri"]
        M1(("Başla"))
        M2["Siparişlerim'den<br/>iade formunu doldurur"]
        M2b["E-postayla<br/>iade talebi gönderir"]
        M3["Paketi barkodlu<br/>etiketle kargoya verir"]
        M4((("Para iadesi<br/>yapıldı")))
        M5((("İade<br/>reddedildi")))
    end

    subgraph AI["Yapay Zekâ Servisi (LLM)"]
        L0["E-postadan sipariş no, ürün<br/>ve açıklamayı ayrıştırır"]
        L1["Açıklamayı sınıflandırır,<br/>istisnaları işaretler,<br/>güven skoru verir"]
    end

    subgraph SYS["İade Sistemi (otomasyon)"]
        S0{"Bilgiler<br/>tam mı?"}
        S0b["Müşteriye form<br/>bağlantısı gönderir"]
        S1["İade kaydı oluşturur,<br/>siparişle eşleştirir"]
        S2{"Kurallara uygun ve<br/>istisna yok mu?"}
        S3["Onaylar, iade barkodu üretir,<br/>depoya bildirir (bildirim)"]
        S5{"Tutar eşik üstü<br/>veya şüpheli mi?"}
        S4["Ödemeyi tetikler<br/>(bildirim)"]
        S6["Gerekçeli red<br/>bildirimi gönderir"]
    end

    subgraph MH["Müşteri Hizmetleri"]
        H1["İstisna kuyruğundaki<br/>talebi inceler"]
        H2{"Onaylıyor<br/>mu?"}
        H3["Depo reddini inceler,<br/>kararı verir"]
    end

    subgraph DEP["Depo"]
        D1["Barkodu okutur,<br/>kayıt otomatik açılır"]
        D2["Yazılı kriterlere<br/>göre kontrol eder"]
        D3{"Uygun<br/>mu?"}
    end

    subgraph FIN["Finans"]
        F1["Eşik üstü veya şüpheli<br/>ödemeyi onaylar"]
    end

    M1 --> M2 --> S1
    M1 --> M2b --> L0 --> S0
    S0 -- Evet --> S1
    S0 -- Hayır --> S0b --> M2
    S1 --> L1 --> S2
    S2 -- Evet --> S3
    S2 -- Hayır --> H1 --> H2
    H2 -- Evet --> S3
    H2 -- Hayır --> S6
    S3 --> M3
    M3 -- "kargo 2-3 gün" --> D1 --> D2 --> D3
    D3 -- Evet --> S5
    D3 -- Hayır --> H3 --> S6 --> M5
    S5 -- Hayır --> S4
    S5 -- Evet --> F1 --> S4
    S4 --> M4

    classDef oto fill:#dbeafe,stroke:#2563eb,color:#000
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#000
    class S0,S0b,S1,S2,S3,S4,S5,S6 oto
    class L0,L1 ai
```

| Renk | Anlamı |
|---|---|
| Mavi | Kural tabanlı otomasyon (İade Sistemi) |
| Mor | Yapay zekâ (LLM) |
| Renksiz | İnsan |

"(bildirim)" yazan adımlarda müşteriye otomatik e-posta/SMS gider ve Siparişlerim sayfasındaki iade durumu güncellenir. Bu yüzden AS-IS'teki ayrı "İadem nerede?" akışı TO-BE'de yoktur.

## 4.3 Otomatik Onay Kuralları

Bir talebin otomatik onaylanması için **tüm** koşullar sağlanmalıdır. Kurallar iş birimi tarafından yazılı hale getirilir (KN4) ve sistemde yapılandırılabilir parametrelerdir.

| # | Kural | Veri kaynağı |
|---|---|---|
| R1 | Teslim tarihinden itibaren ≤ 14 gün geçmiş | Sipariş sistemi |
| R2 | Ürün iadeye uygun kategoride (ambalajı açılmış iç giyim, mayo gibi hijyen ürünleri hariç) | Ürün kataloğu |
| R3 | İade edilen adet ≤ sipariş edilen adet ve ürün daha önce iade edilmemiş | Sipariş sistemi |
| R4 | LLM istisna işareti koymamış (kusur, hasar, şikâyet, yasal tehdit yok) | LLM çıktısı |
| R5 | LLM güven skoru ≥ 0,80 | LLM çıktısı |

Koşullardan biri bile sağlanmazsa talep **reddedilmez**, istisna kuyruğuna düşer ve bir insan karar verir.

## 4.4 Yapay Zekâ (LLM) Bileşeni

| | Ayrıştırma (L0) | Sınıflandırma ve istisna tespiti (L1) |
|---|---|---|
| **Girdi** | Maskelenmiş e-posta metni | Maskelenmiş müşteri açıklaması + ürün kategorisi |
| **Çıktı** | Sipariş no, ürün, adet, açıklama (JSON) | Neden kategorisi, istisna işareti ve türü, güven skoru (JSON) |
| **Hata durumunda** | Alan bulunamazsa müşteriye form bağlantısı gider | Güven < 0,80 ise talep insana gider |
| **Kim karar verir?** | Kimse; yalnızca veri çıkarır | Kurallar veya insan; LLM yalnızca yönlendirir |

**Neden kategorileri:** Beden/kalıp · Beklentiyi karşılamadı · Fikir değişikliği · Kusurlu/hasarlı · Yanlış ürün · Diğer

**Güvenlik ve uyum önlemleri:**

- **Veri maskeleme (KVKK):** Ad, telefon, e-posta, adres ve kart bilgileri LLM'e gönderilmeden önce maskelenir. Sipariş no, ayrıştırmadan sonra sistem tarafında eşleştirilir.
- **İnsan denetimi:** LLM hiçbir talebi tek başına reddedemez veya onaylayamaz.
- **Denetim kaydı:** Her LLM çağrısının girdisi (maskelenmiş), çıktısı ve model sürümü kayıt altına alınır.
- **Kalite izleme:** Müşteri hizmetlerinin istisna kuyruğunda düzelttiği sınıflandırmalar, LLM doğruluğunu ölçmek için kullanılır (bkz. [Bölüm 8](08-kpi-ve-kazanim.md)).

## 4.5 Kök Neden → Çözüm Eşlemesi

| Kök neden | Çözüm | Otomasyon türü | Ortadan kalkan / kısalan AS-IS adımı |
|---|---|---|---|
| KN1: Tek kayıt yok | Sipariş sistemine bağlı iade kaydı; otomatik ödeme; durum bildirimi | Entegrasyon + kural | G (iletim), H (toplu ödeme), "İadem nerede?" akışı |
| KN2: Yapılandırılmamış giriş | İade formu; e-posta ayrıştırma; neden sınıflandırma | Form + **LLM** | A (kuyruk), B (eksik bilgi), iade nedeni raporu |
| KN3: Talep–paket bağı yok | İade barkodu / kargo kodu, beklenen iadeler listesi | Entegrasyon | E (eşleştirme) |
| KN4: Kurallar yazılı değil | Yazılı iade politikası, otomatik onay kuralları (R1–R5) | Kural + **LLM** (istisna tespiti) | A (kuyruk), C (elle kontrol) |

## 4.6 AS-IS ve TO-BE Karşılaştırması

Kargo hariç, şirketin kontrolündeki bekleme süreleri:

| Adım | AS-IS | TO-BE (rutin talep, ~%80) | TO-BE (istisna, ~%20) |
|---|---|---|---|
| A: Talebin ele alınması | 1 gün | Dakikalar (otomatik) | ≤ 4 iş saati (öncelikli kuyruk) |
| B: Eksik bilgi döngüsü | +1,5 gün (%35) | Yok (form zorunlu alanları) | Yok |
| E: Paket eşleştirme | 1,5 gün | Yok (barkod) | Yok |
| Depo kontrolü | Eşleştirmeye dahil | ≤ 1 iş günü (SLA) | ≤ 1 iş günü |
| G: Departmanlar arası iletim | 1 gün | Yok (tek kayıt) | Yok |
| H: Ödeme | 2 gün | Anında | Eşik üstüyse ≤ 1 iş günü |
| **Toplam (kargo hariç)** | **5,5–7 gün** | **≤ 1 iş günü** | **≤ 2,5 iş günü** |

Rutin/istisna oranı ve eşik değerleri [varsayımlar](../varsayimlar.md) dosyasındadır (V18–V21).

## 4.7 Bilinçli Olarak Otomatikleştirilmeyenler

| Adım | Neden insanda kaldı |
|---|---|
| Depoda fiziksel ürün kontrolü | Etiket, kullanım izi ve hasar kontrolü fiziksel bir iş. Fotoğrafla yapay zekâ kontrolü Faz 2 adayı. |
| Red kararı | Müşteri ilişkisi ve yasal risk taşıyor; her red bir insan tarafından verilir ve gerekçelendirilir. |
| İstisnai taleplere yanıt yazma | Bu fazda LLM yanıt taslağı üretmiyor. Önce sınıflandırma doğruluğu ölçülecek, sonra değerlendirilecek. |
| Değişim (başka beden gönderme) | Kapsam dışı ([Bölüm 1](01-paydas-ve-problem.md#14-kapsam)), Faz 2 adayı. |
