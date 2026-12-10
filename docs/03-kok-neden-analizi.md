# 3. Darboğaz ve Kök Neden Analizi

> **Yaklaşım:** Üç adımda ilerliyoruz. (1) Bölüm 2'deki süreleri kullanarak zamanın **nerede** kaybedildiğini sıralıyoruz. (2) Balık kılçığı diyagramıyla olası nedenleri kategorilere ayırıyoruz. (3) En büyük üç darboğaz için 5 Neden ile **asıl nedene** iniyoruz. Hedef süreçteki (TO-BE) her değişiklik buradaki bir kök nedene bağlanacak.

## 3.1 Darboğaz Sıralaması

Kargo süresi şirketin kontrolünde olmadığı için hesaba katılmamıştır. "Ortalama katkı", adımın bekleme süresinin, o adımı yaşayan taleplerin oranıyla çarpımıdır.

| Sıra | Adım ([Bölüm 2](02-as-is-surec.md)) | Bekleme | Sıklık | Talep başına ortalama katkı | Payı | Kümülatif |
|---|---|---|---|---|---|---|
| 1 | **H**: Finansın toplu ödeme gününü beklemesi | 2 gün | %100 | 2,0 gün | %33 | %33 |
| 2 | **E**: Depoda paketi talep ile eşleştirme | 1,5 gün | %100 | 1,5 gün | %25 | %58 |
| 3 | **A**: Talebin e-posta kutusunda beklemesi | 1 gün | %100 | 1,0 gün | %17 | %75 |
| 4 | **G**: Sonucun Depo → MH → Finans iletimi | 1 gün | %100 | 1,0 gün | %17 | %92 |
| 5 | **B**: Eksik bilgi döngüsü | 1,5 gün | %35 | 0,5 gün | %8 | %100 |
| | **Toplam** | | | **≈ 6 gün** | | |

**Sonuç:** İlk üç adım, şirketin kontrolündeki bekleme süresinin **%75'ini** oluşturuyor. 5 Neden analizi bu üç adıma uygulanmıştır.

### İş yükü açısından darboğaz

Süre dışında bir de **iş yükü** darboğazı var. "İadem nerede?" sorularını yanıtlamak, iade başına müşteri hizmetleri işinin **~%20'sini** (18 dakikanın 3,6 dakikası) tüketiyor. Bu iş tamamen sürecin görünmez olmasından kaynaklanıyor ve hiçbir değer katmıyor.

## 3.2 Balık Kılçığı (Ishikawa) Diyagramı

```mermaid
mindmap
  root((İade 7-10 gün sürüyor))
    Süreç
      Ödemeler haftada 2 kez toplu yapılıyor
      Her departman geçişi e-postayla
      Depo gelecek paketleri önceden bilmiyor
      Talep formu yok, talep serbest metin
    Teknoloji
      Excel ile sipariş paneli entegre değil
      Ortak e-posta kutusunda atama ve önceliklendirme yok
      Müşterinin durumu görebileceği ekran yok
    Veri
      Excel tek doğru kaynak değil
      Elle girişte yüzde 4 hata
      İade nedeni serbest metin
      Pakette iade kodu çoğu zaman yok
    İnsan
      MH mesaisinin yarıdan fazlası rutin işe gidiyor
      Yoğun dönemlerde kuyruk uzuyor
      Durum bilgisi kişilerin e-postalarında kalıyor
    Politika
      İade kabul kriterleri yazılı değil
      Ödeme öncesi elle kontrol zorunluluğu
      Hizmet seviyesi hedefi tanımlı değil
```

## 3.3 5 Neden Analizi

### Darboğaz 1: Finansın toplu ödeme beklemesi (2 gün)

| # | Soru | Cevap |
|---|---|---|
| 1 | Para iadesi neden ortalama 2 gün bekliyor? | Finans ödemeleri haftada iki kez (Salı/Cuma) toplu yapıyor. |
| 2 | Neden toplu yapılıyor? | Her ödemeden önce Excel satırı siparişle elle karşılaştırılıyor. Bunu tek tek yapmak zahmetli olduğu için iş biriktiriliyor. |
| 3 | Neden elle karşılaştırma gerekiyor? | Excel'deki veriye güvenilmiyor (~%4 hata: yanlış sipariş no, yanlış tutar). |
| 4 | Neden Excel'de hata var? | Sipariş bilgisi sistemden çekilmiyor, müşteri hizmetleri tarafından elle yazılıyor. |
| 5 | Neden elle yazılıyor? | **İade kaydı sipariş sistemine bağlı değil**; iade süreci sistem dışında, Excel'de yürüyor. |

> Ödeme altyapısı tekil iadeye izin veriyor ([V17](../varsayimlar.md)). Yani toplu ödeme teknik bir kısıt değil, güvenilmeyen verinin yarattığı kontrol yükünün sonucu.

### Darboğaz 2: Depoda paket eşleştirme (1,5 gün)

| # | Soru | Cevap |
|---|---|---|
| 1 | Depo paketi neden hemen işleme alamıyor? | Paketin hangi iade talebine ait olduğunu bulmak zaman alıyor. |
| 2 | Neden bulmak zor? | Paketin üzerinde çoğu zaman yalnızca müşteri adı var; iade kodu yazılmamış. |
| 3 | Neden iade kodu yazılmıyor? | Kod müşteriye e-postada düz metin olarak gidiyor; müşteri yazmayı unutuyor ya da yanlış yazıyor. Kod kargo etiketiyle bağlantılı değil. |
| 4 | Depo neden hangi paketlerin geleceğini önceden bilmiyor? | Onaylanan talepler müşteri hizmetlerinin Excel'inde; depo bu listeyi düzenli görmüyor, eşleştirme için MH'ye soruyor. |
| 5 | Neden? | **Talep ile fiziksel paket arasında sistemsel bir bağ (barkod/kargo kodu) yok** ve departmanlar ortak bir kayıt yerine e-posta ile çalışıyor. |

### Darboğaz 3: Talebin e-posta kutusunda beklemesi (1 gün)

| # | Soru | Cevap |
|---|---|---|
| 1 | Talep neden ortalama 1 gün bekliyor? | Talepler ortak e-posta kutusunda geliş sırasıyla, elle okunuyor. |
| 2 | Neden kuyruk oluşuyor? | Her talep okunup anlaşılıyor, sipariş panelinde kontrol ediliyor ve Excel'e işleniyor. Ekibin bir kısmı da o sırada "iadem nerede?" sorularıyla meşgul. |
| 3 | Neden her talep elle işleniyor? | Talepler serbest metin. Sipariş no, ürün, neden gibi bilgiler yapılandırılmış alanlarda gelmiyor ve ~%35'inde eksik. |
| 4 | Talepler çoğunlukla rutin olduğu halde neden hepsi aynı şekilde işleniyor? | Rutin talepleri (süre içinde, standart ürün, beden değişikliği) istisnalardan (kusurlu ürün, süre aşımı) ayıran bir **kural veya sınıflandırma yok**. |
| 5 | Neden yok? | **İade kuralları yazılı değil ve talep girişi yapılandırılmamış**; ekip kuralları deneyimle uyguluyor. |

## 3.4 Kök Nedenler

| Kod | Kök neden | Etkilediği darboğazlar | Çözüm yönü (Bölüm 4'te netleşecek) |
|---|---|---|---|
| **KN1** | İade süreci için sipariş sistemine bağlı, tek bir kayıt yok (Excel + e-posta) | H, E, G, "iadem nerede?" | Ortak iade kaydı (tek doğru kaynak) + otomatik durum bildirimi |
| **KN2** | Talep girişi yapılandırılmamış (serbest metin e-posta) | A, B, iade nedeni raporlanamıyor | Yapılandırılmış iade formu; serbest metin açıklamalar için yapay zekâ ile sınıflandırma |
| **KN3** | Talep ile fiziksel paket arasında sistemsel bağ yok | E | Talebe bağlı iade kargo kodu / barkod |
| **KN4** | İade kuralları ve hizmet seviyesi hedefleri yazılı değil | A, H, depo kararlarında tutarsızlık | Yazılı iade politikası, kurala dayalı otomatik onay, SLA tanımı |

### Önemli çıkarım

En büyük darboğaz (finans, %33) **yapay zekâ gerektirmiyor**. Bu darboğaz bir veri güvenilirliği ve entegrasyon sorunu. Yapay zekânın en çok değer kattığı yer KN2: serbest metin açıklamaları anlamlandırmak ve iade nedenlerini raporlanabilir hale getirmek.

Bu yüzden TO-BE tasarımında yapay zekâyı her adıma koymak yerine yalnızca **belirsizliğin olduğu** adımlarda kullanacağız. Kurallarla çözülebilen adımları kurallarla çözeceğiz.
