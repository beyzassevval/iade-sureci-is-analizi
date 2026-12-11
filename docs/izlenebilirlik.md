# İzlenebilirlik Matrisi

Her kök nedenin hangi gereksinimle çözüldüğünü, her gereksinimin hangi user story ile karşılandığını ve hangi test senaryosuyla doğrulandığını gösterir. Bu sayede test edilmemiş gereksinim ya da gereksinime dayanmayan test kalmaz.

**Kapsam notu:** 10 user story, tüm Must gereksinimlerini karşılar. FR-10, FR-20, FR-21 (Should) ve FR-22 (Could) bilinçli olarak sonraki sprintlerin backlog'unda bırakılmıştır ve bu sürümde test edilmez. Uçtan uca senaryolar (E2E-01 – E2E-03) birden çok gereksinimi birlikte doğruladığı için tabloda ayrıca gösterilmemiştir; kapsamları [7.5](07-test-senaryolari.md#75-uçtan-uca-senaryolar)'tedir.

**Zincir:** Kök neden ([Bölüm 3](03-kok-neden-analizi.md)) → Gereksinim ([Bölüm 5](05-brd.md)) → User story ([Bölüm 6](06-user-stories.md)) → Test senaryosu ([Bölüm 7](07-test-senaryolari.md))

| Gereksinim | Öncelik | Kök neden | User story | Test senaryosu |
|---|---|---|---|---|
| FR-01 | M | KN2 | US-01 | TC-01, TC-03 |
| FR-02 | M | KN2 | US-01 | TC-02 |
| FR-03 | S | KN2 | US-02 | TC-05 |
| FR-04 | S | KN2 | US-02 | TC-06, TC-07 |
| FR-05 | M | KN1 | US-01 | TC-01, TC-04, TC-05 |
| FR-06 | M | KN2 | US-03 | TC-08, TC-09, TC-12 |
| FR-07 | M | KN4 | US-04 | TC-13, TC-36, TC-40 |
| FR-08 | M | KN4 | US-05 | TC-14, TC-15, TC-19, TC-37, TC-38, TC-39, TC-41 |
| FR-09 | M | KN4 | US-05 | TC-16, TC-17, TC-18 |
| FR-10 | S | KN4 | *Backlog* | *Bu sürümde yok* |
| FR-11 | M | KN3 | US-04 | TC-13, TC-16 |
| FR-12 | S | KN3 | US-06 | TC-20 |
| FR-13 | M | KN3, KN4 | US-06 | TC-21, TC-22, TC-24 |
| FR-14 | M | KN1 | US-06 | TC-23 |
| FR-15 | M | KN1 | US-07 | TC-25, TC-26, TC-27, TC-42, TC-44, TC-45 |
| FR-16 | M | KN1 | US-08 | TC-28, TC-29, TC-30, TC-43 |
| FR-17 | M | KN1 | US-09 | TC-31, TC-33 |
| FR-18 | M | KN1 | US-09 | TC-32 |
| FR-19 | S | KN2 | US-10 | TC-34, TC-35 |
| FR-20 | S | KN4 | *Backlog* | *Bu sürümde yok* |
| FR-21 | S | KN2 | *Backlog* | *Bu sürümde yok* |
| FR-22 | C | KN4 | *Backlog* | *Bu sürümde yok* |
| NFR-01 | M | — | US-04 | TC-13, TC-46 |
| NFR-02 | M | — | US-07 | TC-25, TC-46 |
| NFR-03 | S | — | US-09 | TC-31, TC-46 |
| NFR-04 | M | — | Story dışı | TC-47 |
| NFR-05 | M | — | US-03 | TC-11, TC-12, TC-48 |
| NFR-06 | S | — | Story dışı | Canlı ortamda izleme ([7.4](07-test-senaryolari.md#74-fonksiyonel-olmayan-gereksinim-testleri)) |
| NFR-07 | M | KN2 | US-03 | TC-10, TC-35, TC-49 |
| NFR-08 | M | — | Story dışı | Devreye alma kontrol listesi ([7.4](07-test-senaryolari.md#74-fonksiyonel-olmayan-gereksinim-testleri)) |
| NFR-09 | M | — | Tamamlanma tanımı | TC-50 |
| NFR-10 | M | — | Tamamlanma tanımı | TC-16, TC-30, TC-51 |
| NFR-11 | M | — | Story dışı | TC-52 |
| NFR-12 | M | — | Story dışı | TC-53 |
| NFR-13 | S | — | Story dışı | TC-54 |
