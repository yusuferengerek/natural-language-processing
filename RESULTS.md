# İngilizce-Türkçe Çeviri Sonuçları

> **Durum:** Tam veriyle eğitim koşusu henüz yapılmadı. Ölçüm değerleri koşu tamamlanınca eklenecektir.

## Test ölçümleri

| Model | Embedding | Test kaybı ↓ | Doğruluk ↑ | BLEU ↑ |
|---|---|---:|---:|---:|
| GRU | GloVe | koşu bekleniyor | koşu bekleniyor | koşu bekleniyor |

`↑` yüksek değer, `↓` düşük değer tercih edilir.

## Eğitim kaybı

Epoch başına eğitim ve doğrulama kaybı grafiği koşudan sonra eklenecektir.

## Deney düzeni

- Eğitim: 340.589, doğrulama: 37.831, test: 94.615 cümle çifti.
- Epoch: 10, batch size: 256, embedding boyutu: 100, GRU birimi: 64, `seed=42`.
- Test kaybı ve doğruluk tüm test kümesinde, BLEU testin ilk 5.000 cümlesinde hesaplanır.

## Sonuçları okurken

- Doğruluk, decoder'a doğru önceki kelimeler verilerek ölçülür. Modelin kendi başına ürettiği çevirinin kalitesini BLEU gösterir.
- Testteki Türkçe kelimelerin %2,39'u, İngilizce kelimelerin %0,29'u eğitimde hiç geçmez. Bu kelimeler test kaybı ve doğruluk hesabının dışında kalır. BLEU referansları ise bu kelimeleri içerir, yani model onları üretemediği için puan kaybeder.
- BLEU her cümle için tek referans kullanır. Doğru ama farklı kurulmuş bir çeviri düşük puan alabilir.
- Tek koşu ve tek tohum kullanılır. Sonuçlar tekrarlı koşuların ortalaması değildir.
