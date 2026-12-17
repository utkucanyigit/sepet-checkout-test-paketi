# Sepet ve Checkout Test Paketi (Sauce Demo)

Sauce Demo (saucedemo.com) üzerinde, bir QA sürecini baştan sona uygulamak için hazırladığım çalışma projesi. Gereksinimden test senaryosuna, hata kaydından sonuç raporuna kadar tüm adımlar Jira ve Excel ile izlenebilir şekilde bağlandı.

> Not: Sauce Demo, test çalışması için herkese açık bir demo sitedir. Bu proje gerçek bir müşteri işi değil, bir portfolyo çalışmasıdır.

## Süreç

Story (gereksinim) → test senaryoları → hata (Bug) → Story'ye bağlantı → sonuç raporu

## Kapsam

| Jira | Story | Senaryolar |
| --- | --- | --- |
| SDQ-2 | Ürünleri sepete ekleme ve çıkarma | SC-01 ... SC-05 |
| SDQ-3 | Checkout bilgi formu | SC-06 ... SC-09 |
| SDQ-4 | Sipariş tamamlama | SC-10, SC-11 |

Her senaryo iki kullanıcıyla çalıştırıldı: `standard_user` (normal) ve `problem_user` (hatalı davranış gösteren demo kullanıcı).

## Sonuçlar

| Gösterge | Sayı |
| --- | --- |
| Senaryo | 11 |
| Çalıştırma | 22 |
| Geçti | 15 |
| Kaldı | 5 |
| Engellendi | 2 |
| Bulunan hata | 2 |

### Bulunan hatalar

- **SDQ-5:** problem_user ile Remove düğmesi çalışmıyor (SC-03, SC-05 kaldı)
- **SDQ-6:** problem_user ile Last Name yazarken First Name siliniyor (SC-06, SC-07, SC-09 kaldı, SC-10 ve SC-11 engellendi)

### Öğrendiklerim

- Hata sayısı ile başarısız senaryo sayısı aynı şey değildir: 7 senaryo etkilendi, sebep 2 hata.
- Bir hata sonraki adımları engelliyorsa senaryo "Kaldı" değil "Engellendi" olarak işaretlenir.
- Kabul kriterleri net ve test edilebilir olmalı. İlk yazdığım "Remove düğmesi değişir" kriteri belirsizdi, hangi ürünün düğmesi olduğunu açıkça yazacak şekilde düzelttim.
- Beklenen sonuç, sitenin gösterdiği değere bakarak değil, hesaplayarak yazılır (Item total, %8 vergi, Total).

## Dosyalar

- `Sepet-Test-Senaryolari-Story1.xlsx`: tüm senaryolar (üç sekme: Story 1, 2, 3)
- `SDQ-5.png`, `SDQ-6.png`: Jira hata kayıtları

## Jira hata kayıtları

### SDQ-5
![SDQ-5](SDQ-5.png)

### SDQ-6
![SDQ-6](SDQ-6.png)
## Araçlar

Jira (Scrum), Excel, Chrome DevTools
