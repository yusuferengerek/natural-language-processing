# GRU + GloVe ile İngilizce-Türkçe Çeviri

Bu proje, İngilizce cümleleri Türkçeye çeviren kelime tabanlı bir encoder-decoder modeli eğitir ve modeli eğitimde görülmeyen cümlelerle ölçer. Kodun tamamı [Translate.ipynb](Translate.ipynb) içindedir.

## Sonuç

| Test kaybı ↓ | Doğruluk ↑ | BLEU ↑ |
|---:|---:|---:|
| 3,9344 | %45,57 | 5,77 |

Epoch tablosu, kayıp grafiği ve yorumlar [deney sonuçları raporundadır](RESULTS.md).

## Model

| Bölüm | Yapı |
|---|---|
| Encoder embedding | 100 boyut, GloVe (`glove.6B.100d`) ile başlar, eğitimde güncellenir |
| Encoder | 3 katman GRU, katman başına 64 birim |
| Decoder embedding | 100 boyut, rastgele başlar, eğitimde öğrenilir |
| Decoder | 3 katman GRU, katman başına 64 birim |
| Çıkış | Türkçe sözlükteki her kelime için bir skor (Dense) |

Encoder'ın son durumu, üç decoder katmanının da başlangıç durumudur. İngilizce cümle encoder'a ters sırayla verilir. Çeviri sırasında her adımda en yüksek skorlu kelime seçilir (greedy decoding).

## Veri kümesi

`translate.txt`, her satırı `İngilizce<TAB>Türkçe` biçiminde olan 473.035 cümle çifti içerir. Verinin tamamı kullanılır. Dosya boyutu nedeniyle depoda yer almaz.

| Bölme | Cümle çifti |
|---|---:|
| Eğitim | 340.589 |
| Doğrulama | 37.831 |
| Test | 94.615 |

Aynı İngilizce cümlenin bütün çevirileri aynı bölmede tutulur, bu nedenle test cümleleri eğitimde görülmez. Bölme sabit tohumla (`42`) yapılır.

Sözlükler yalnızca eğitim cümlelerinden öğrenilir ve üst sınır konmaz. Padding dahil İngilizce sözlük 19.201, Türkçe sözlük 79.874 kelimedir. Cümleler İngilizcede 11, Türkçede başlangıç ve bitiş işaretleri dahil 10 token ile sınırlanır.

## Eğitim ayarları

- Epoch: `10`, batch size: `256`
- Kayıp: sparse categorical cross-entropy. Padding tokenleri kayba katılmaz.
- Optimizer: RMSprop (`learning_rate=1e-3`)

## Ölçümler

- **Test kaybı ve doğruluk:** Tüm test kümesinde, decoder'a doğru önceki kelimeler verilerek (teacher forcing) kelime başına hesaplanır.
- **BLEU:** Testin ilk 5.000 cümlesinde, modelin kendi ürettiği çevirilerle hesaplanır. Küçük harfe çevrilmiş ve noktalaması atılmış metin tek referansla karşılaştırılır.
- **Eğitim kaybı grafiği:** Her epoch için eğitim ve doğrulama kaybını gösterir.

## Çalıştırma

1. `translate.txt` dosyasını Drive'da `My Drive/translate-project` klasörüne koyun. `glove.6B.100d.txt` orada yoksa not defteri indirir (862 MB zip).
2. [Translate.ipynb](Translate.ipynb) not defterini Colab'da GPU çalışma zamanıyla açın.
3. Hücreleri yukarıdan aşağıya çalıştırın.

Sonuçlar `MyDrive/results` klasörüne yazılır. Bu koşunun dosyaları depodaki [results](results) klasöründedir:

| Dosya | İçerik |
|---|---|
| `hafta13_gru_glove.csv` | Test kaybı, doğruluk, BLEU ve koşu ayarları |
| `hafta13_gru_glove_history.csv` | Epoch başına eğitim ve doğrulama kaybı |
| `hafta13_gru_glove_loss.png` | Eğitim kaybı grafiği |

Eğitim yarıda kesilirse hücreleri baştan çalıştırın, son biten epoch'tan devam eder. Sıfırdan eğitmek için `translate-project/hafta13_gru_glove_backup` klasörünü silin.
