# İzlenebilirlik Matrisi

Her kök nedenin hangi gereksinimle çözüldüğünü, her gereksinimin hangi user story ile karşılandığını ve hangi test senaryosuyla doğrulandığını gösterir. Bu sayede test edilmemiş gereksinim ya da gereksinime dayanmayan test kalmaz.

**Kapsam notu:** 10 user story, tüm Must gereksinimlerini karşılar. FR-10, FR-20, FR-21 (Should) ve FR-22 (Could) bilinçli olarak sonraki sprintlerin backlog'unda bırakılmıştır.

**Zincir:** Kök neden ([Bölüm 3](03-kok-neden-analizi.md)) → Gereksinim ([Bölüm 5](05-brd.md)) → User story ([Bölüm 6](06-user-stories.md)) → Test senaryosu ([Bölüm 7](07-test-senaryolari.md))

| Gereksinim | Öncelik | Kök neden | User story | Test senaryosu |
|---|---|---|---|---|
| FR-01 | M | KN2 | US-01 | *Bölüm 7* |
| FR-02 | M | KN2 | US-01 | *Bölüm 7* |
| FR-03 | S | KN2 | US-02 | *Bölüm 7* |
| FR-04 | S | KN2 | US-02 | *Bölüm 7* |
| FR-05 | M | KN1 | US-01 | *Bölüm 7* |
| FR-06 | M | KN2 | US-03 | *Bölüm 7* |
| FR-07 | M | KN4 | US-04 | *Bölüm 7* |
| FR-08 | M | KN4 | US-05 | *Bölüm 7* |
| FR-09 | M | KN4 | US-05 | *Bölüm 7* |
| FR-10 | S | KN4 | *Backlog* | *Bölüm 7* |
| FR-11 | M | KN3 | US-04 | *Bölüm 7* |
| FR-12 | S | KN3 | US-06 | *Bölüm 7* |
| FR-13 | M | KN3, KN4 | US-06 | *Bölüm 7* |
| FR-14 | M | KN1 | US-06 | *Bölüm 7* |
| FR-15 | M | KN1 | US-07 | *Bölüm 7* |
| FR-16 | M | KN1 | US-08 | *Bölüm 7* |
| FR-17 | M | KN1 | US-09 | *Bölüm 7* |
| FR-18 | M | KN1 | US-09 | *Bölüm 7* |
| FR-19 | S | KN2 | US-10 | *Bölüm 7* |
| FR-20 | S | KN4 | *Backlog* | *Bölüm 7* |
| FR-21 | S | KN2 | *Backlog* | *Bölüm 7* |
| FR-22 | C | KN4 | *Backlog* | *Bölüm 7* |
| NFR-01 | M | — | US-04 | *Bölüm 7* |
| NFR-02 | M | — | US-07 | *Bölüm 7* |
| NFR-03 | S | — | US-09 | *Bölüm 7* |
| NFR-05 | M | — | US-03 | *Bölüm 7* |
| NFR-07 | M | KN2 | US-03 | *Bölüm 7* |
| NFR-04, 06, 08–13 | | — | Tüm story'ler (tamamlanma tanımı) veya story dışı | *Bölüm 7* |
