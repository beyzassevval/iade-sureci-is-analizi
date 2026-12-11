# 8. KPI'lar ve Tahmini Kazanım

> **Yaklaşım:** [Bölüm 1](01-paydas-ve-problem.md)'deki taslak hedefler (H1–H4) burada ölçülebilir KPI'lara dönüştürülmüştür. Her KPI için bugünkü değer, hedef, veri kaynağı ve sorumlu tanımlanmıştır. Hızlanmanın kontrol kaybına yol açmadığını izlemek için ayrıca koruma KPI'ları belirlenmiştir. Kazanım hesabında serbest kalan iş gücü, "azaltılacak personel" olarak değil **serbest kalan kapasite** olarak ele alınır. Otomatik onay oranı henüz doğrulanmamış bir tahmin olduğu için hesap üç senaryoyla yapılmıştır. Tüm sayılar [varsayımlara](../varsayimlar.md) dayanır.

## 8.1 Hedef KPI'lar

| Kod | KPI | Tanım | Bugün | Hedef | Veri kaynağı | Sıklık | Sahibi |
|---|---|---|---|---|---|---|---|
| KPI-1 (H1) | İade sonuçlanma süresi | Paketin depoya ulaşması → ödemenin tetiklenmesi (medyan ve %90'lık dilim) | ~4,5 gün (E+G+H) | ≤ 2 iş günü | İade kaydı zaman damgaları | Haftalık | Operasyon müdürü |
| KPI-2 | Talep onay süresi | Talebin alınması → onay veya istisna kararı | 1–2,5 gün (A, +B) | Rutin: ≤ 60 sn; istisna: ≤ 4 iş saati (BR-08) | İade kaydı zaman damgaları | Haftalık | MH yöneticisi |
| KPI-3 (H2) | "İadem nerede?" oranı | En az bir kez durum soran müşterisi olan iadeler / tüm iadeler | %55 | ≤ %15 | MH destek kayıtları ("iade durumu" etiketi) | Aylık | MH yöneticisi |
| KPI-4 (H3) | MH'nin iade işine ayırdığı pay | İade işlerine harcanan MH saati / toplam MH saati | ~%55 | ≤ %25 | İşlem başı süre ölçümü (aşağıya bkz.) | Aylık | MH yöneticisi |
| KPI-5 (H4) | Kategorize iade oranı | Neden kategorisi atanmış iadeler / tüm iadeler | %0 | %100 | İade kaydı | Aylık | Kategori yöneticisi |
| KPI-6 | Otomatik onay oranı | Kurallarla otomatik onaylanan talepler / tüm talepler | — | ≥ %80 (V18) | İade kaydı | Haftalık | Operasyon müdürü |
| KPI-7 | Elle giriş hatası | Düzeltme gerektiren iade kaydı veya ödeme / tüm iadeler | ~%4 | ≤ %0,5 | Ödeme düzeltme kayıtları | Aylık | Finans |
| KPI-8 | Yasal süre aşımı | Cayma bildiriminden itibaren 14 günde ödenmeyen iadeler (BR-02) | Ölçülmüyor | 0 | İade kaydı zaman damgaları | Aylık | Finans |

**KPI-4 nasıl ölçülür?** MH ekibi aynı anda iade dışı işler de yaptığı için iade işine harcanan süre sistemden doğrudan okunamaz. Ölçüm iki yolla yapılır: (1) istisna kuyruğunda bir talebin açılması ile karara bağlanması arasındaki süre sistemden alınır; (2) "iadem nerede?" sorularının sayısı destek kayıtlarından alınıp ortalama yanıt süresiyle çarpılır. Bu yöntem yaklaşık bir değer verir. Bu yüzden KPI-4, sonucu doğrudan ölçülebilen KPI-1, KPI-2 ve KPI-3 ile birlikte yorumlanmalıdır.

## 8.2 Koruma KPI'ları

Hedef KPI'lar süreci hızlandırmayı ölçer. Koruma KPI'ları ise bu hızın kalite, kontrol veya müşteri memnuniyeti pahasına elde edilip edilmediğini izler. Bir koruma KPI'ı eşiği aşarsa hedef KPI'lar iyi görünse bile kural parametreleri gözden geçirilir.

| Kod | KPI | Tanım | Eşik | Neden izleniyor? |
|---|---|---|---|---|
| G1 | Hatalı otomatik onay | Otomatik onaylanıp depoda "uygun değil" bulunan iadeler / otomatik onaylananlar | ≤ %5 (AS-IS depo red oranı, V23) | Kurallar fazla gevşekse depo reddi artar |
| G2 | LLM sınıflandırma doğruluğu | 1 − (MH'nin düzelttiği kategoriler / MH'nin incelediği talepler) | ≥ %90 (NFR-11) | Model canlıda zamanla bozulabilir. FR-21 raporu backlog'da olduğu için ilk sürümde aylık sorguyla izlenir |
| G3 | Finans onay kuyruğunda bekleme | Finans kuyruğuna düşen talebin onaylanma süresi | ≤ 1 iş günü | Yüksek tutarlı iadeler hızlanmazsa müşteri memnuniyeti düşer ve KPI-8 riske girer |
| G4 | Sık iade oranı | BR-07 "sık iade" gerekçesiyle finans kuyruğuna düşen talepler / tüm talepler | Başlangıç ölçümünden belirgin artış olmaması | Anında ödeme, kötüye kullanımı (sahte iade) teşvik edebilir ([5.9 Riskler](05-brd.md#59-riskler)) |
| G5 | İade memnuniyeti | Ödeme sonrası tek soruluk anket (1–5) | Başlangıç ölçümünün altına düşmemesi | Otomasyon, istisna yaşayan müşteride "muhatap bulamama" hissi yaratabilir |

## 8.3 Ölçüm Planı

**Başlangıç ölçümü yapılmadan iyileşme gösterilemez.** AS-IS değerleri (%55, 4,5 gün, %4) gözleme dayalı tahminlerdir. Bu yüzden yeni sistem devreye alınmadan önce mevcut süreç ölçülür.

| Aşama | Süre | Yapılacaklar |
|---|---|---|
| 1. Başlangıç ölçümü | 4 hafta (geliştirmeyle paralel) | Excel ve e-posta kayıtlarından 200 iadelik örneklemle KPI-1, 2, 3, 7 hesaplanır; MH ekibinde 1 haftalık zaman kaydıyla KPI-4 ölçülür; G5 anketi başlatılır |
| 2. Pilot | 8 hafta | Yeni süreç tüm iadeler için devreye alınır; haftalık KPI gözden geçirmesi yapılır; V18 ve V22–V26 varsayımları gerçek verilerle güncellenir |
| 3. Değerlendirme | Pilotun sonunda | KPI'lar başlangıç ölçümüyle karşılaştırılır; kural parametreleri (R1–R5 eşikleri) gerekirse ayarlanır; Faz 2 adayları ([4.7](04-to-be-surec.md#47-bilinçli-olarak-otomatikleştirilmeyenler)) önceliklendirilir |

## 8.4 Tahmini Kazanım

### 8.4.1 İade başına iş süresi

| Ekip | AS-IS (iade başına) | TO-BE (iade başına) | TO-BE hesabı |
|---|---|---|---|
| Müşteri hizmetleri | 18 dk | 3,2 dk (beklenen senaryo) | İstisna payı × 10 dk (V22) + %5 depo reddi × 5 dk (V23) + %15 × 1,3 × 5 dk "iadem nerede?" (V24) |
| Depo | 10 dk | 6,6 dk | 6,5 dk (V25) + %5 × 2 dk fotoğraf ve gerekçe |
| Finans | 2 dk | ≈ 0,3 dk | %4 × 5 dk finans onayı + günlük mutabakat kontrolü (V26) |

MH'de AS-IS'teki işlerin çoğu (talebi okuma, Excel kaydı, teslim tarihi kontrolü, depo sonucunu iletme, bildirim gönderme) TO-BE'de ya otomatik yapılır ya da tamamen ortadan kalkar. MH'ye yalnızca istisnalar kalır. Depoda ürün kontrolü (5 dk) **değişmez**, çünkü fiziksel bir iştir; kazanım eşleştirme ve bildirim adımlarından gelir.

### 8.4.2 Üç senaryo

Senaryolar yalnızca otomatik onay oranında farklılaşır. Bu oran MH'nin istisna kuyruğuna ne kadar zaman ayıracağını belirler. Depo ve finans süreleri bu orandan bağımsızdır.

| | Kötümser | Beklenen | İyimser |
|---|---|---|---|
| Otomatik onay oranı | %60 | %80 (V18) | %90 |
| MH (saat/ay) | 900 → 261 | 900 → 161 | 900 → 111 |
| Depo (saat/ay) | 500 → 330 | 500 → 330 | 500 → 330 |
| Finans (saat/ay) | 100 → 16 | 100 → 16 | 100 → 16 |
| **Toplam (saat/ay)** | **1.500 → 607** | **1.500 → 507** | **1.500 → 457** |
| **Serbest kalan kapasite** | **893 saat/ay ≈ 5,6 kişi** | **993 saat/ay ≈ 6,2 kişi** | **1.043 saat/ay ≈ 6,5 kişi** |
| TL karşılığı (aylık) | ≈ 335.000 TL | ≈ 372.000 TL | ≈ 391.000 TL |
| TL karşılığı (yıllık) | ≈ 4,0 milyon TL | ≈ 4,5 milyon TL | ≈ 4,7 milyon TL |
| MH'nin iade işine ayırdığı pay (KPI-4) | %16 | %10 | %7 |

*Kişi = 160 saat/ay (V16); TL karşılığı = saat × 375 TL (V15 ÷ V16).*

**Yorum:**

- Kazanımın büyük kısmı otomatik onay oranından değil, **tek kayıt ve otomatik akıştan** geliyor. Oran %80'den %60'a düştüğünde serbest kalan kapasite yalnızca ~%10 azalıyor. Bu yüzden projenin gerekçesi V18 tahmininin tutmasına bağlı değil.
- H3 hedefi (≤ %25) kötümser senaryoda bile karşılanıyor. Bölüm 1'de hedef temkinli konmuştu; pilot sonuçlarına göre yükseltilebilir.
- **Hesabın en hassas olduğu varsayım V24'tür.** "İadem nerede?" oranı hedeflenen %15 yerine %25 olursa MH yükü ayda ~33 saat artar. Bu artış yine de sonucu değiştirmez.

### 8.4.3 Kampanya dönemi

NFR-04'e göre kampanya dönemlerinde günde ~300 talep gelir. Bu yükü AS-IS'te karşılamak için MH ekibinin günde **90 saat** (300 × 18 dk) iade işi yapması gerekir. Bu, 10 kişilik ekibin tamamının (80 saat) tüm mesaisinden fazladır. Kampanya sonrasında bu yüzden birikme oluşur ve 14 günlük yasal süre riske girer. TO-BE'de aynı yük beklenen senaryoda günde **~16 saat** (2 kişi), kötümser senaryoda **~26 saat** (3–4 kişi) tutar.

### 8.4.4 Serbest kalan kapasite nasıl kullanılır?

Serbest kalan kapasite, ekipten kişi çıkararak elde edilen bir tasarruf olarak hesaplanmamıştır. Bunun iki nedeni var. Birincisi, AS-IS değerleri tahmindir ve pilotla doğrulanmalıdır. İkincisi, ekip yeni sürecin tasarımına ve testine dahil edilmiştir; "otomasyon iş kaybı demek" algısı benimsenmeyi zorlaştırır ([5.9 Riskler](05-brd.md#59-riskler)). Kapasitenin olası kullanım alanları:

- **Büyüme:** Sipariş hacmi arttığında iade işi için ek MH ve depo alımı gerekmez.
- **Kampanya dönemleri:** Geçici personel ve fazla mesai ihtiyacı azalır (8.4.3).
- **Daha değerli işler:** MH için satış öncesi destek ve istisnai müşterilerle daha kaliteli iletişim; finans için mutabakat ve kontrol.

### 8.4.5 Hesaba katılmayanlar

| Konu | Neden hesapta yok? |
|---|---|
| Yatırım ve işletme maliyeti (geliştirme, LLM API, SMS, bakım) | Yazılım ekibi ve satın alma tarafından tahmin edilecek. Yatırım kararı, bu bölümdeki fayda ile o maliyet tahmininin karşılaştırılmasıyla verilir. LLM ve SMS maliyeti iade başına yeni bir işletme gideri olarak eklenecektir. |
| Geçiş dönemi verim kaybı | Pilotun ilk haftalarında ekip yeni sisteme alışırken süreler varsayımlardan uzun olabilir. |
| Müşteri memnuniyeti ve tekrar satın alma | Önemli bir fayda, ancak güvenilir bir parasal karşılığı için başlangıç ölçümü (G5) gerekir. |
| Yasal ve itibar riski | 14 günlük süre aşımının (KPI-8) önlenmesi, şikâyet ve yaptırım riskini azaltır; parasal karşılığı tahmin edilmemiştir. |
| İade oranının düşmesi | İade nedeni raporu (US-10) ürün sorunlarını görünür kılar. Ancak ürünü iyileştirme aksiyonları kapsam dışıdır ([1.4](01-paydas-ve-problem.md#14-kapsam)). Örnek olarak, iade oranı %15'ten %14'e inerse ayda 200 iade daha az olur. Bu fayda proje dışındaki aksiyonlara bağlı olduğu için hesaba katılmamıştır. |

## 8.5 Sonuç

İade süreci bugün tek bir kayıt olmadan, e-posta ve Excel üzerinden yürüyor. Bir iadenin sonuçlanması kargo hariç 5,5–7 gün sürüyor ve ekipler ayda ~1.500 saatini bu işe ayırıyor. Önerilen süreçte rutin talepler kurallarla onaylanıyor, yapay zekâ yalnızca sınıflandırma ve istisna tespiti yapıyor, ödeme depo onayıyla tetikleniyor ve müşteri her adımda kendiliğinden bilgilendiriliyor. Böylece paket depoya ulaştıktan sonra iade en geç 2 iş gününde sonuçlanıyor. Ayda ~900–1.050 saatlik kapasite serbest kalıyor ve kampanya dönemleri ekibi aşmadan karşılanabiliyor. Sonraki adımlar, açık soruların ([1.5](01-paydas-ve-problem.md#15-açık-sorular), [7.6](07-test-senaryolari.md#76-test-tasarımında-ortaya-çıkan-açık-sorular)) paydaşlarla yanıtlanması, maliyet tahmininin alınması ve başlangıç ölçümünün başlatılmasıdır.
