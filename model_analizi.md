# Görev 2: Model Analizi

| Örnek | Gerçek | Tahmin | Güven | Sonuç | Karar (eşik %80) |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | Yanlış | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | Yanlış | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | Yanlış | İnsan kontrolü |

## Accuracy
Doğru tahmin / toplam = 3 / 6 = **%50**

## Precision (L sınıfı)
Model 4 ve 5. örneklerde **L** tahmini yapmıştır.

- TP = 1 (Örnek 5)
- FP = 1 (Örnek 4)
- Precision = TP / (TP + FP) = 1 / 2 = **%50**

## İnsan kontrolü
Örnek 4 ve 6 insan kontrolüne gönderilir.

## Yüksek güvenli yanlış tahmin
Örnek 2: gerçek sınıf L iken model %84 güvenle K demiştir. Eşiği geçtiği için hata otomatik kabul edilir.

## Yüksek güven neden doğruluk garantisi değildir?
Güven skoru modelin kendi tahminine verdiği değerdir, gerçeğin ölçümü değildir. Model kötü kalibre olabilir; benzer tabelalar, bulanıklık, kötü ışık veya eğitim verisinde az görülen durumlar yüksek güvenli hatalara yol açabilir. Altı örnek de genel bir sonuç çıkarmak için çok azdır.
