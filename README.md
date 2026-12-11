# E-Ticaret İade Süreci: İş Analizi Vaka Çalışması

Orta ölçekli, kurgusal bir giyim e-ticaret şirketinin elle yürütülen müşteri iade sürecini analiz eden ve yapay zekâ ile otomasyon destekli bir hedef süreç öneren iş analizi çalışması.

## Problem

İade talepleri e-postayla geliyor, Excel'e elle işleniyor ve depoyla yazışılarak takip ediliyor. Bir iade **7–10 günde** sonuçlanıyor, müşterilerin yarıdan fazlası "iadem nerede?" diye soruyor ve müşteri hizmetleri mesaisinin büyük kısmı tekrarlayan işlere gidiyor.

## İçindekiler

| # | Bölüm | İçerik |
|---|---|---|
| 1 | [Paydaş analizi ve problem tanımı](docs/01-paydas-ve-problem.md) | Paydaş tablosu, güç/ilgi matrisi, problem bildirimi, kapsam |
| 2 | [Mevcut durum (AS-IS) süreç modeli](docs/02-as-is-surec.md) | Kulvarlı süreç diyagramı, "iadem nerede?" akışı, adım süreleri |
| 3 | [Darboğaz ve kök neden analizi](docs/03-kok-neden-analizi.md) | Darboğaz sıralaması, balık kılçığı, 5 Neden, 4 kök neden |
| 4 | [Hedef durum (TO-BE) süreç modeli](docs/04-to-be-surec.md) | Otomasyon ve yapay zekâ noktaları işaretli süreç, onay kuralları, LLM tasarımı |
| 5 | [İş gereksinimleri dokümanı (BRD)](docs/05-brd.md) | İş kuralları, 22 fonksiyonel ve 13 fonksiyonel olmayan gereksinim (MoSCoW), riskler |
| 6 | [User story'ler ve kabul kriterleri](docs/06-user-stories.md) | 10 story, olumsuz senaryolar dahil Given/When/Then, tamamlanma tanımı |
| 7 | [Test senaryoları](docs/07-test-senaryolari.md) | Test stratejisi, 54 test senaryosu (sınır değer ve NFR dahil), LLM değerlendirme seti, uçtan uca senaryolar, açık sorular |
| 8 | [KPI'lar ve tahmini kazanım](docs/08-kpi-ve-kazanim.md) | 8 hedef ve 5 koruma KPI'ı, ölçüm planı, üç senaryolu kapasite kazanımı |

Tüm sayısal varsayımlar: [varsayimlar.md](varsayimlar.md) · Kök neden → gereksinim → user story → test zinciri: [izlenebilirlik matrisi](docs/izlenebilirlik.md)

## Kullanılan yöntemler

Paydaş analizi (güç/ilgi matrisi) · BPMN mantığında süreç modelleme (Mermaid) · Kök neden analizi · BRD · Given/When/Then kabul kriterleri · KPI tanımlama

> Bu çalışmadaki şirket ve tüm sayılar kurgusaldır; varsayımlar açıkça belirtilmiştir.
