# İngilizce-Türkçe Çeviri Sonuçları

GRU + GloVe modeli 10 epoch eğitildi. Test kümesinde kelime başına kayıp **3,9344**, doğruluk **%45,57**, BLEU **5,77** oldu. Kayıp her epoch'ta düştü, ancak BLEU düşük: modelin kendi ürettiği çeviriler referans çevirilerle az örtüşüyor.

## Test ölçümleri

| Model | Embedding | Test kaybı ↓ | Doğruluk ↑ | BLEU ↑ |
|---|---|---:|---:|---:|
| GRU | GloVe | 3,9344 | %45,57 | 5,77 |

BLEU 0-100 ölçeğindedir. `↑` yüksek değer, `↓` düşük değer tercih edilir.

## Eğitim kaybı

![Epoch başına eğitim ve doğrulama kaybı](results/hafta13_gru_glove_loss.png)

| Epoch | Eğitim kaybı | Doğrulama kaybı |
|---:|---:|---:|
| 1 | 6,9592 | 6,3678 |
| 2 | 6,0972 | 5,7746 |
| 3 | 5,5868 | 5,3061 |
| 4 | 5,1679 | 4,9621 |
| 5 | 4,8425 | 4,6928 |
| 6 | 4,5766 | 4,4534 |
| 7 | 4,3615 | 4,2982 |
| 8 | 4,1854 | 4,1613 |
| 9 | 4,0335 | 4,0388 |
| 10 | 3,8984 | 3,9326 |

## Bulgular

1. **Eğitim 10 epoch'ta doyuma ulaşmadı.** Doğrulama kaybı her epoch'ta düştü, son epoch'ta da 0,1062 azaldı. Daha uzun eğitim muhtemelen kaybı biraz daha düşürür.
2. **Belirgin bir aşırı öğrenme yok.** Son epoch'ta eğitim kaybı 3,8984, doğrulama kaybı 3,9326. Test kaybı (3,9344) doğrulama kaybına çok yakın.
3. **Doğruluk tek başına çeviri kalitesini göstermez.** Doğruluk ölçülürken decoder her adımda doğru önceki kelimeyi görür. BLEU'da ise kendi ürettiği kelimelerle devam eder ve hatalar birikebilir.
4. **Modelin kapasitesi sınırlı.** Tüm İngilizce cümle 64 boyutlu tek bir vektöre sıkıştırılır ve attention yoktur. Düşük BLEU'nun olası bir nedeni budur, ancak bu koşu tek başına bunu kanıtlamaz.

Kaynak dosyalar: [ölçümler](results/hafta13_gru_glove.csv), [epoch kayıtları](results/hafta13_gru_glove_history.csv).

## Deney düzeni

- Eğitim: 340.589, doğrulama: 37.831, test: 94.615 cümle çifti.
- Epoch: 10, batch size: 256, embedding boyutu: 100, GRU birimi: 64, `seed=42`.
- Test kaybı ve doğruluk tüm test kümesinde, BLEU testin ilk 5.000 cümlesinde hesaplanır.

## Sonuçları okurken

- Doğruluk, decoder'a doğru önceki kelimeler verilerek ölçülür. Modelin kendi başına ürettiği çevirinin kalitesini BLEU gösterir.
- Testteki Türkçe kelimelerin %2,39'u, İngilizce kelimelerin %0,29'u eğitimde hiç geçmez. Bu kelimeler test kaybı ve doğruluk hesabının dışında kalır. BLEU referansları ise bu kelimeleri içerir, yani model onları üretemediği için puan kaybeder.
- BLEU her cümle için tek referans kullanır. Doğru ama farklı kurulmuş bir çeviri düşük puan alabilir.
- Tek koşu ve tek tohum kullanılır. Sonuçlar tekrarlı koşuların ortalaması değildir.
