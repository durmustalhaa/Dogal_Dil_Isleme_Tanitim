<div align="center">

# 🤟 İşaret Dili → Türkçe Cümle → Ses

**Kamerada yapılan işaretleri (ASL) tanır, Türkçe cümleye çevirir ve sesli okur.**

![Kelime](https://img.shields.io/badge/kelime-50-5ED3A8)
![Doğruluk](https://img.shields.io/badge/do%C4%9Fruluk-%2586%2C0-5ED3A8)
![Lisans](https://img.shields.io/badge/lisans-t%C3%BCm%20haklar%C4%B1%20sakl%C4%B1d%C4%B1r-555555)

<img src="docs/demo.gif" alt="WHERE + BATHROOM: Tuvalet nerede?  HEAD + HURT: Başım ağrıyor." width="800">

<sub>Uygulamanın ekranı. Görüntü kamera yerine <a href="#kaynaklar">asl-signs veri setindeki</a> kayıtların noktalarıyla oluşturuldu; tahminler ve cümleler gerçek modelin çıktısı.</sub>

</div>

> Bu repo projeyi tanıtır. Kaynak kod ve eğitilmiş modeller paylaşılmamaktadır.

## Ne yapar?

Kullanıcı kameranın karşısında işaretleri sırayla yapar. Program her işareti bir kelime olarak tanır. Eller yaklaşık 1 saniye aşağıda kalınca kelimeleri düzgün bir Türkçe cümleye çevirir ve sesli okur.

| İşaretler | Söylenen cümle |
|---|---|
| WHERE + BATHROOM | Tuvalet nerede? |
| HEAD + HURT | Başım ağrıyor. |
| YESTERDAY + MILK | Dün süt istedim. |
| GIVE + MOM + WATER | Anneme su verir misiniz? |
| GOODBYE + TOMORROW | Yarın görüşürüz. |

## Nasıl çalışır?

```mermaid
flowchart LR
    A[Kamera] --> B[El ve vücut<br/>noktaları]
    B --> C[İşaret bölücü]
    C --> D[İşaret modeli<br/>kelime]
    D --> E[Bağlam<br/>düzeltmesi]
    E --> F[Çeviri<br/>Türkçe cümle]
    F --> G[Ses]
```

1. **Noktaları bulma.** MediaPipe, her karede iki elin ve üst gövdenin 48 noktasını bulur. Noktalar omuzlara göre ölçeklenir; böylece kişinin kameraya uzaklığı ve kadrajdaki yeri sonucu daha az etkiler.
2. **İşareti ayırma.** Eller görününce işaret başlar, inince biter. Her işaret 30 karelik bir diziye dönüştürülür.
3. **Kelimeyi tanıma.** Diziyi dört yapay sinir ağı birlikte değerlendirir: ikisi evrişim + dikkat ağı, ikisi çift yönlü GRU. Ağlar önce 250 ASL kelimesiyle, sonra projenin 50 kelimesiyle eğitildi; veri setine ek olarak kendi kayıtlarımız da kullanıldı. Model emin değilse kelime eklenmez.
4. **Bağlama bakma.** Model iki kelime arasında kararsızsa cümlenin geri kalanı yardımcı olur. Örneğin WHERE'den sonra BATHROOM, HOT'tan daha olasıdır.
5. **Cümle kurma.** Kelimeler, Seq2Seq (dikkat mekanizmalı GRU) bir modelle Türkçe cümleye çevrilir. Modelin öğrenmediği dizilerde kurallar devreye girer.
6. **Seslendirme.** Cümle, önceden hazırlanmış ses kliplerinden okunur. Klibi olmayan cümlelerde yedek olarak gTTS kullanılır.

**Gizlilik:** Kamera görüntüsü kaydedilmez.

## Tanınan kelimeler

| Konu | İşaretler |
|---|---|
| 👋 Selamlaşma ve cevap | HELLO merhaba · GOODBYE güle güle · YES evet · NO hayır · PLEASE lütfen · THANK_YOU teşekkürler |
| ❓ Soru | WHERE nerede · WHO kim · WHY neden |
| 🏥 Sağlık | SICK hasta · HURT ağrı · HEAD baş · EYE göz |
| 🍽️ Yiyecek ve içecek | WATER su · DRINK içecek · MILK süt · FOOD yemek · CHOCOLATE çikolata · HUNGRY aç · THIRSTY susamış · HOT sıcak |
| 🙂 Duygu ve durum | HAPPY mutlu · SAD üzgün · SLEEPY uykulu · FINE iyi · BAD kötü · LIKE beğendim |
| 👪 Aile ve hayvan | MOM anne · DAD baba · BROTHER kardeş · GRANDMA büyükanne · GRANDPA dede · CHILD çocuk · CAT kedi · DOG köpek |
| 🏠 Yer ve eşya | HOME ev · BATHROOM tuvalet · CAR araba · BOOK kitap |
| ✋ Eylem | GO git · WAIT bekleyin · GIVE verin · OPEN açık · CLOSE kapalı · FINISH bitti |
| 🕐 Zaman | NOW şimdi · LATER sonra · TOMORROW yarın · YESTERDAY dün · NIGHT gece |

## Sonuçlar

Eğitimde hiç görülmeyen 4 kişinin 3820 kaydında, 50 kelimeyle:

| Ölçüm | Sonuç |
|---|---|
| Doğru kelime ilk sırada | **%86,0** |
| Doğru kelime ilk 3'te | **%94,0** |
| Uygulamanın işaret bölücüsü ve güven eşiğiyle tam doğru | %75,7 |

<details>
<summary>Kelime kelime doğruluk grafiği</summary>

![Kelime bazında doğruluk](docs/kelimeler.png)

</details>

### Sınırlar

- Yeni kişilerde en zayıf kelimeler: HURT %43, GIVE %49, NIGHT %53, GO %55, SICK %57.
- Arkadan gelen ışık ve kadraj dışına çıkan eller tanımayı zorlaştırabilir.
- Program Türk İşaret Dili'ni değil, Amerikan İşaret Dili'ni (ASL) tanır.
- Bu bir ders projesidir; gerçek bir işaret dili çevirmeninin yerini tutmaz. Yalnızca 50 kelimeyi tek tek tanır, ASL'nin dil bilgisini çözmez.

## Kaynaklar

**Veri seti:** [Google - Isolated Sign Language Recognition (asl-signs)](https://www.kaggle.com/competitions/asl-signs), Isolated Sign Language Recognition Corpus 1.0. Deaf Professional Arts Network ve Georgia Institute of Technology tarafından sağlanmıştır. Lisans: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

*Yapılan değişiklikler:* Projede el ve üst gövde noktaları seçildi, omuzlara göre ölçeklendi ve her kayıt 30 kareye indirildi ya da uzatıldı. Yukarıdaki animasyon bu verideki birkaç kaydın noktalarından çizildi. Veri setinin kendisi bu repoda yer almaz. Veriyi sağlayanların bu projeyle bir bağı yoktur ve projeyi onayladıkları anlamına gelmez.

**Kullanılan araçlar:** [MediaPipe](https://github.com/google-ai-edge/mediapipe) (el ve vücut noktaları), [PyTorch](https://pytorch.org) (modeller), [ElevenLabs](https://elevenlabs.io) (ses klipleri), [gTTS](https://github.com/pndurette/gTTS) (yedek ses).

## Ekip

Burak Şahin Özay · Durmuş Talha İnan · Emirhan Çimen

Doğal Dil İşleme dersi dönem projesi

## Lisans

© 2026 Burak Şahin Özay, Durmuş Talha İnan, Emirhan Çimen. **Tüm hakları saklıdır.**

Yazılı izin olmadan bu projenin hiçbir bölümü kullanılamaz, kopyalanamaz, değiştirilemez ya da dağıtılamaz. Ayrıntılar: [LICENSE](LICENSE). Veri seti kendi lisansına tabidir.
